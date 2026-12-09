---
layout: post
title: "From Bare Metal to Programmable Infrastructure: Operating 60 Kubernetes Clusters with Kamaji, Cluster API, Metal3 and Ceph"
subtitle: We don't just hand customers bare-metal clusters. We built a programmable physical layer that hosts dozens of isolated Kubernetes control planes and manages the lifecycle of their worker nodes independently. Here's how the Dell PowerEdge fleet and the orchestration on top of it actually fit together.
description: A field report on running a programmable bare-metal platform — a Dell PowerEdge fleet driven over Redfish, Hosted Control Planes with Kamaji, node lifecycle with Cluster API and Metal3/Ironic, Ceph for storage, and management cells for blast-radius isolation.
image:
  path: /assets/og-programmable-bare-metal.png
  width: 537
  height: 860
  alt: "From Bare Metal to Programmable Infrastructure — an illustrative Dell PowerEdge rack — Lucen Labs blog"
---

*This is **Part 1** of a series on running a bare-metal Kubernetes platform at scale. It unifies the two foundational pieces — the physical fleet and the orchestration layer — into one story, told through a hypothetical case study: an industrial **Digital Twin platform** running on bare metal. A later part covers the GPU and Token-as-a-Service layer that rides on top of all of this. Every number here comes from a representative build; treat them as illustrative engineering assumptions, not measured benchmarks or an SLA.*

Most "bare-metal Kubernetes" write-ups stop at a satisfying but shallow milestone: PXE-boot some servers, run an installer, and you have a cluster. That's provisioning. It is not a platform.

Our case study makes that concrete. Imagine an industrial technology company running a **Digital Twin platform** across **20 facilities** — live digital representations of physical equipment, fed by plant telemetry, driving simulations and analytics. Each facility runs three workload clusters (edge acquisition, twin runtime, simulation/analytics), which is where the **60 clusters** come from. These are systems that cannot simply stop, sitting in plants nobody walks into casually.

The moment you have to run those 60 clusters — each needing its own control plane, its own node pools, its own upgrade cadence, and a blast radius that doesn't take everyone down at once — provisioning stops being the hard part. The hard part is turning racks of physical servers into something you can *drive with an API*, the same way you drive VMs in a cloud.

That reframes the whole objective. So before anything else, here is the thesis the rest of this series is built on:

> **The goal is not to provision bare-metal Kubernetes clusters. It is to build a programmable physical infrastructure capable of hosting and operating many isolated Kubernetes control planes, while independently managing the lifecycle of their worker nodes.**

Those are two separable problems — *hosting control planes* and *managing worker nodes* — and keeping them separate is what makes the whole thing scale. Let's walk through both layers, bottom to top.

## The fleet: Dell PowerEdge as a programmable substrate

Underneath all 60 clusters sits a single fleet of **Dell PowerEdge** servers. They are not "the servers for cluster X." They are a pool of physical capacity that gets *allocated* into four distinct roles:

| Role | What runs there | Why it's separate |
|---|---|---|
| **Management clusters** | The orchestration brain — Kamaji, Cluster API, Metal3, GitOps controllers | Must survive any single tenant failing; it's the control plane *for* control planes |
| **Ceph storage** | Distributed block/object storage for every layer above it | Storage lifecycle is independent from compute lifecycle |
| **Tenant worker pools** | The actual bare-metal worker nodes customers schedule pods onto | Each pool is owned by one tenant and recycled on demand |
| **GPU compute pools** | Accelerated nodes for inference and model serving (see the later post) | Scarce, expensive, scheduled differently from CPU nodes |

In a representative build this is roughly **120 PowerEdge nodes** — a mix of **R660** (1U, compute-dense) and **R760** (2U, storage- and GPU-friendly) — split something like 6 nodes for management, 18 for Ceph, ~84 for tenant workers, and ~12 for GPU. The exact ratio flexes; the point is that a node's role is an *assignment*, not a hardwired identity.

![An illustrative Dell PowerEdge rack: a top-of-rack switch, two 1U management servers, four 1U tenant workers, two 2U GPU servers, three 2U Ceph storage servers with front drive bays, and a power distribution unit — one physical expression of the four role pools.](/assets/dell-poweredge-rack.svg)

And here's the thing the orchestration layer quietly depends on: a Kubernetes cluster can reschedule a pod off a sick node, but it cannot fix a failing DIMM, a degraded NVMe drive, a stale firmware baseline or a dead power supply. At ten servers you handle those by hand. At 120 — some of them in facilities nobody visits casually — hand-management is the bottleneck. The platform only works if the *physical* layer is as API-driven as everything above it.

### Out-of-band: driving a server without its OS

The feature that makes PowerEdge programmable isn't the CPU count — it's the **iDRAC**, the baseboard management controller (BMC) baked into every server. The iDRAC runs on its own processor and its own network port, *independent of the operating system*. That independence is the whole game:

- You can inspect and provision a server **before any OS exists** on it.
- You can still read health, power state and logs **after the OS has crashed** — the box is dead to SSH but the iDRAC answers fine.

So the automation never has to assume a working OS to manage the machine. That's what "out-of-band" buys you, and it's why a reinstall or a diagnosis doesn't require someone standing at the rack.

### Redfish: the server as a REST resource

The iDRAC exposes its capabilities through **Redfish**, a DMTF-standard HTTP+JSON API. Instead of scraping proprietary CLI output, a controller treats the physical server as a tree of resources it can `GET` and `PATCH`:

| Redfish resource | What it exposes |
|---|---|
| `Systems` | CPU, memory, BIOS, overall health |
| `Chassis` | Power, thermals, physical state |
| `Storage` | Controllers, drives, RAID |
| `EthernetInterfaces` | NICs and link state |
| `UpdateService` | Firmware inventory and updates |
| `EventService` | Health-event subscriptions |

The catch worth stating up front: Redfish *standardizes the model*, but firmware generations and vendor OEM extensions differ. Robust automation **discovers capabilities** rather than assuming every server supports every operation — a lesson that bites anyone who writes one code path for a mixed fleet.

### From one server to a fleet

A Redfish endpoint per server is necessary but not sufficient — you still need fleet-level coordination: inventory, health rollups, firmware-compliance baselines and job orchestration across hundreds of boxes. In the Dell world that's **OpenManage Enterprise**, and lifecycle operations get wired into **Ansible** (via Dell's OpenManage modules) so BIOS attributes, firmware baselines and Server Configuration Profiles live in Git and get reconciled — Infrastructure-as-Code reaching all the way down to the metal:

```
physical server → iDRAC → Redfish → Ansible / profiles → fleet automation
```

Each server carries a **hardware profile** — a versioned contract (`compute-v1`, `storage-v1`, `gpu-v1`) describing its BIOS, firmware baseline, RAID layout, NIC config and PCIe requirements. A node's role is then *derived from its approved profile and observed capabilities*, never from a hostname someone typed once.

### A lifecycle, not an on/off switch

A powered-on server is not a ready server. Each machine moves through an explicit lifecycle, and transitions are gated by conditions, not optimism:

`Discovered → Inspected → Classified → Compliant → Available → Allocated`, plus `Maintenance`, `Quarantined` and `Retired` for the unhappy paths.

A box with a degraded storage controller does **not** reach `Available` just because its BMC pings. This is where reconciliation beats a pile of scripts: the system continuously compares *expected config*, *observed config* and *policy*, and decides whether to repair, retry, alert or quarantine.

### Hardware failures as first-class events

Physical servers rarely fail cleanly — they *degrade*. A drive starts logging errors; memory throws corrected-ECC events; a PSU loses redundancy; a thermal sensor creeps past a threshold. If those signals stay trapped inside each iDRAC, you find out when a workload falls over.

So hardware telemetry flows out as infrastructure events: `iDRAC → Redfish events → fleet manager → event collector → health controller`, feeding a dashboard, a maintenance workflow, and the platform layer. The crucial design rule is that the **hardware controller and the Kubernetes layer stay separate but coordinated**: the hardware controller knows a node is *unhealthy*; only Kubernetes knows whether it's *safe to drain*. Conflate those two and you reboot a server out from under live workloads. (Worth noting: full iDRAC telemetry streaming is a licensed, generation-dependent feature — the pipeline has to be designed around what your actual servers can emit, not what a datasheet promises.)

Put together, the physical layer looks like this — a stack of control-plane layers standing between the Digital Twin platform and the raw PowerEdge fleet, with config flowing down and health flowing up:

![A layered architecture for programmable physical infrastructure. The Digital Twin platform (60 clusters, 20 facilities) sits on top and consumes capacity over an asynchronous, off-critical-path link. Below it, three control-plane layers: infrastructure automation (Ansible + controllers, profiles in Git), fleet management (OpenManage Enterprise), and a lifecycle & health controller. Beneath those, out-of-band management via iDRAC + Redfish on an isolated BMC network, and at the base the Dell PowerEdge fleet partitioned into management, Ceph storage, tenant worker and GPU pools.](/assets/programmable-infrastructure-architecture.svg)

With that substrate in place — programmable, inventoried, profiled, observed — the question becomes: what do we build on top of it?

## Hosting control planes: Kamaji and Tenant Control Planes

The classic way to give a team a cluster is to dedicate three (or five) servers just to run *their* Kubernetes control plane — the API server, etcd, scheduler, controller-manager. Do that 60 times and you've burned **180+ servers running nothing but control planes** before a single customer workload exists. It's wasteful, slow to provision, and a nightmare to upgrade.

**[Kamaji](https://kamaji.clastix.io/)** inverts this. Instead of dedicating hardware per control plane, Kamaji runs each tenant's control plane as **pods inside a shared management cluster**. Each one is a **Tenant Control Plane (TCP)**: a fully isolated, independently versioned Kubernetes control plane — but packaged as a Deployment, not a rack of servers.

The consequences are large:

- **Density.** Dozens of control planes consolidate onto the management fleet. Provisioning a new cluster's brain goes from "rack and install servers" to "schedule some pods" — minutes, not days.
- **Isolation without dedication.** Each TCP is its own API server and its own data store; tenants can't see each other. They just happen to share physical hosts.
- **Boring upgrades.** Upgrading a tenant's control plane is a controlled rollout of a Deployment, independent of every other tenant.

Crucially, a TCP has *no worker nodes of its own by default*. It's a control plane looking for a body. Giving it one — bare-metal workers — is the second problem.

## Managing worker nodes: Cluster API + the Kamaji provider

**[Cluster API](https://cluster-api.sigs.k8s.io/)** (CAPI) is the Kubernetes-native way to describe clusters *as Kubernetes objects*. You write a `Cluster`, a `MachineDeployment`, a set of `Machine`s — and controllers reconcile reality toward that spec. It's declarative infrastructure: the same loop that keeps your Deployments at the right replica count, applied to clusters.

CAPI is deliberately pluggable. Two kinds of providers matter here:

- The **control-plane provider** — here, the **Kamaji CAPI provider** — says "the control plane for this cluster is a Kamaji TCP." That's the bridge: CAPI asks for a control plane, Kamaji hands back a TCP.
- The **infrastructure provider** — here, **Metal3** — says "the worker Machines are physical servers."

This separation is the whole trick. The control plane's lifecycle (hosted, upgraded, scaled as pods by Kamaji) is fully decoupled from the worker nodes' lifecycle (physical servers, provisioned and recycled by Metal3). You can roll a tenant's nodes without touching their control plane, and vice versa.

## Turning servers into nodes: Metal3, BMO and Ironic

So how does a declarative `Machine` object become a booted, kubelet-running Dell server? Through three layers:

- **[Metal3](https://metal3.io/)** — the CAPI infrastructure provider for bare metal. It represents each physical server as a `BareMetalHost` (BMH) custom resource. Your cluster's physical inventory becomes Kubernetes objects you can `kubectl get`.
- **Bare Metal Operator (BMO)** — the controller that reconciles those `BareMetalHost` objects: enroll a server, inspect it, provision an OS image onto it, deprovision it when it's released.
- **[Ironic](https://ironicbaremetal.org/)** — the battle-tested OpenStack bare-metal engine BMO drives under the hood. Ironic does the unglamorous work: control power, set the boot device, stream an OS image onto local disk, hand the node back.

### Dell Redfish integration

This is where the top of the stack reaches all the way down to the fleet. Ironic talks to each PowerEdge through its **Redfish** driver, hitting the iDRAC to power-cycle the box, set it to network-boot, and write the image. The loop closes:

```
Cluster API Machine
  → Metal3 BareMetalHost
    → Bare Metal Operator
      → Ironic
        → Redfish  →  iDRAC  →  physical PowerEdge
```

A `kubectl scale` on a `MachineDeployment` becomes, several controllers later, a Redfish power-on against an iDRAC. That's the entire value proposition of a programmable fleet in one chain. In a representative build, a released worker goes from "wiped" back to "Ready in its tenant cluster" in roughly **8–12 minutes**, unattended.

## Storage: Ceph as the orchestration backbone

Compute is only half a platform; everything needs durable storage. We run **[Ceph](https://ceph.io/)** across the dedicated storage nodes, providing:

- **Block** (RBD) for persistent volumes inside tenant clusters.
- **Object** (RGW, S3-compatible) for images, backups and — foreshadowing the later post — model distribution.

Ceph matters here for a reason beyond "we need disks": it lets storage lifecycle be **independent of compute lifecycle**. A worker node can be wiped and reprovisioned in minutes without touching the data, because the data never lived on that node's local disk — it lived in Ceph. That independence is exactly what makes recycling bare-metal workers cheap and safe. A representative cluster runs on the order of **~1.5 PiB raw**, triple-replicated, which is how it keeps serving reads while a node is being rebuilt underneath it.

## Management cells and blast-radius isolation

Running everything from one giant management cluster would recreate the exact failure mode a bare-metal platform is supposed to avoid: one bad upgrade, one overloaded API server, and *all 60 tenants* go dark at once.

So the management layer itself is partitioned into **cells** — independent management clusters, each owning a bounded slice of the fleet (say, **~15 tenant clusters per cell**, so four cells cover sixty). A cell is a complete copy of the orchestration brain: its own Kamaji, its own CAPI controllers, its own Metal3. If one cell has a bad day, the blast radius is that cell's tenants — not the whole platform.

This is the same bulkhead idea I dug into for [cell-based architectures and observability]({{ '/blog/cell-based-architectures-and-their-observability-a-survey/' | relative_url }}), applied one level down: not to the application, but to the infrastructure control plane that *builds* the applications' clusters. And it raises the same hard question — *is the isolation actually holding?* — which is why each cell carries its own telemetry rather than reporting into one shared, single-point-of-failure dashboard.

## Everything reconciles through GitOps

The last piece ties it together: none of this is clicked into existence. The desired state — which cells exist, which tenants live in which cell, how many workers each pool has, which OS image they boot — lives in **Git**. A GitOps controller (Argo CD / Flux style) continuously reconciles the fleet toward that declared state.

That means the *entire platform* is a reconciliation loop, top to bottom:

- Git declares the clusters → CAPI reconciles them.
- CAPI declares control planes → Kamaji reconciles TCPs.
- CAPI declares workers → Metal3/Ironic reconcile physical servers over Redfish.
- Tenants declare volumes → Ceph serves them.

A pull request is now a rack-level change. Drift gets corrected automatically. And rebuilding a cell from scratch is, in principle, "point a fresh management cluster at the repo and wait."

## How one cluster gets born

To make it concrete, here's the life of a single new tenant cluster, end to end:

1. A PR adds a `Cluster` + `MachineDeployment` to Git.
2. GitOps applies it into the right management cell.
3. The Kamaji CAPI provider spins up a **Tenant Control Plane** as pods — the cluster's brain is live in minutes.
4. Metal3 picks free `BareMetalHost`s from the pool; BMO + Ironic power them on via **Redfish/iDRAC** and stream the OS image.
5. Nodes boot, join the TCP, and report `Ready`.
6. Ceph CSI wires up storage; the tenant starts scheduling workloads.

No one touched a server. The whole thing was data in a Git repo, reconciled downward until it became electrons in a Dell PowerEdge.

## Takeaways

- **Provisioning isn't a platform.** Booting servers is the easy 20%. The hard, valuable part is making the physical fleet *API-driven* so clusters can be created, scaled and recycled declaratively.
- **Separate the two lifecycles.** Hosting control planes (Kamaji TCPs, as pods) and managing worker nodes (Metal3 over Redfish, as physical servers) are different problems. Decoupling them is what lets you upgrade one without disturbing the other.
- **Redfish is the hinge.** Everything programmable about the fleet ultimately bottoms out in an out-of-band Redfish call to an iDRAC — manageable before the OS exists and after it crashes. Standardizing on it is what turns "racks" into "capacity," as long as your automation discovers capabilities instead of assuming them.
- **The physical layer has its own blast radius.** A single management switch all iDRACs hang off is a fleet-wide dependency; firmware pushed to 120 boxes at once is a fleet-wide outage. Isolate the BMC network and roll changes in staged maintenance rings.
- **Make storage independent of compute.** Ceph is why wiping and rebuilding a worker in ~10 minutes is safe — the data was never on that box.
- **Partition the control plane too.** Management cells keep a bad day local. The blast-radius discipline you'd apply to an application belongs just as much to the infrastructure that builds it.
- **Declare it in Git.** When the platform is one big reconciliation loop, a pull request becomes a fleet-level operation, and rebuilds become repeatable.

The objective was never sixty clusters. It was a programmable physical substrate that can *keep producing* isolated clusters — control planes and node lifecycles managed independently — without anyone touching a rack. Everything above is how that substrate gets built.

---

*Next, in **Part 2**: what happens when the Digital Twin platform's worker pools carry GPUs — model serving, GPU scheduling, model distribution over Ceph, and metering it all as Token-as-a-Service. Questions or war stories about running bare metal at scale? [Get in touch](mailto:jonathan.m.lucena@gmail.com).*
