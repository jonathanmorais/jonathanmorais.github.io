---
layout: post
title: "Do Your Cells Actually Stay Isolated? A Field Guide to Cell-Based Architectures"
subtitle: Cells promise that one failure stays in one place. Here's how the pattern really works across the industry — and why today's monitoring can't tell you whether the promise is holding.
description: An accessible walkthrough of cell-based (cellular) architectures — what a cell is, how cells really communicate, how isolation is built and where it breaks, and a reference architecture for observing isolation. Based on my survey paper.
image:
  path: /assets/og-cell-based-architectures.png
  width: 1200
  height: 630
  alt: "Do Your Cells Actually Stay Isolated? A field guide to cell-based architectures — Lucen Labs blog"
---

*This is the reader-friendly version of a survey paper I published on Zenodo: [**Cell-Based Architectures and Their Observability: A Survey**](https://doi.org/10.5281/zenodo.24697531). If you want the formal version — full methodology, tables and ~70 references — grab the PDF there (DOI [10.5281/zenodo.24697531](https://doi.org/10.5281/zenodo.24697531), CC BY 4.0).*

Big systems are expected to survive bad hardware, flaky networks, botched deploys and traffic spikes. You can't prevent every failure, so the next best thing is to make sure a failure can only hurt a small slice of your users. The most complete expression of that idea is the **cell-based architecture**.

The pitch is simple and almost too good: split your workload into independent copies called **cells**, send each customer to one cell, and if a cell falls over, only the customers in that cell are affected. Run ten cells, lose one, and 90% of your traffic never notices.

Slack, Roblox, GitLab, AWS, Salesforce and Okta have all built on this pattern. But almost everything written about it lives in engineering blogs and provider docs, not in papers — so the basics are scattered. I spent a while pulling the sources together, and the whole survey turns on one blunt question:

> **Do cells actually stay isolated — and how would you even know?**

Spoiler: mostly they don't, not fully. And our standard monitoring tools are weirdly bad at telling us when isolation slips. Let's walk through it.

## What is a cell, really?

The name comes from a ship's **bulkheads** — the walls that split a hull into watertight compartments so one flooded section doesn't sink the vessel. The old software "bulkhead" meant giving each dependency its own thread or connection pool. A cell applies that idea to the *entire workload*.

AWS puts it cleanly: a cell is "a complete workload, with everything needed to operate independently." There are three moving parts:

- **The cell** — a full, self-contained copy of your stack.
- **The cell router** — "the thinnest possible layer," whose only job is to send each request to the right cell.
- **The control plane** — the admin layer that creates cells, retires them, and migrates customers between them.

The single most important decision is the **partition key**: the thing the router uses to pick a cell (a customer ID, an account, a tenant). A good key keeps almost all of a request's work inside one cell. A bad key — one that cuts across the natural grain of your data — forces cells to constantly talk to each other, which quietly defeats the whole point.

### It's the same idea under many names

A lot of neighbouring concepts get confused with cells:

- **Shards** partition *data*; a cell partitions the *whole stack* — compute, data and dependencies.
- **Deployment stamps** (Microsoft's name) are the same pattern: independent copies including data stores, each serving a set of tenants.
- **Shuffle sharding** assigns each customer a random *combination* of workers instead of one fixed cell, shrinking the blast radius further.
- **Availability zones as cells** — Slack made each AWS AZ a cell, so a problem in one AZ stays in that AZ.

And the boundary is drawn at wildly different sizes depending on who you ask:

| Who | A cell is… | Partitioned by | Size |
|---|---|---|---|
| **AWS** | A complete, independent workload copy | Customer / resource ID | e.g. 10 cells |
| **Azure** (Deployment Stamps) | An independent copy incl. data stores | Tenant | 1+ stamps per region |
| **Slack** | An availability zone with siloed services | Infrastructure (AZ) | one cell per AZ |
| **Roblox** | A set of machines in a data centre | Infrastructure | ~1,400 machines/cell |
| **GitLab** | A self-contained GitLab instance | Organisation | many cells + a legacy one |
| **Okta** | A shared-nothing replica of the whole service | Tenant | 9 production cells (2021) |
| **AWS Physalia** | A tiny replicated key-value store | Volume / client | very many tiny cells |

From ~1,400-machine cells down to tiny Paxos groups serving a handful of disk volumes — "cell" is a shape, not a size.

## Do cells actually talk to each other?

In the ideal world, never. The router sends a request to exactly one cell, and that cell serves it start to finish. Every guide says the same thing: *avoid chatty communication between cells.*

In the real world, **no system achieves zero communication.** When I catalogued it, the cross-cell chatter always falls into six buckets:

1. **Routing & lookup** — every request hits the router first, which has to know which cell owns the key. (GitLab runs a central "Topology Service" for exactly this.)
2. **Shared global services** — some things just can't be partitioned: unique ID generation, identity, odd singletons. DoorDash reportedly parks these in one "global cell."
3. **Replication across cells** — infrastructure-based cells copy services across each other for redundancy (Slack, Roblox).
4. **Customer migration** — the control plane moves customers between cells to rebalance load. It's one of the hardest parts to build.
5. **Cross-cell reads / aggregation** — any "show me data across all customers" feature has to fan out to every cell.
6. **Explicit cell-to-cell APIs** — in WSO2's model, cells call each other only through gateways.

Every one of those is a thread that stitches the cells back together — and therefore a place isolation can leak.

## How isolation is actually enforced

Isolation has to hold at *every* layer a request touches. Here's the whole stack, with who does what:

| Layer | How isolation is enforced |
|---|---|
| **Routing / edge** | Thin router; *drain* traffic away from a sick cell; keep router state alive even if the control plane dies |
| **Network** | "Siloing" — a cell only talks to itself (Slack); zone-aware routing in the service mesh |
| **Compute** | Dedicated clusters / machine groups / accounts per cell; rebuild a whole cell from code |
| **Data** | A store per cell; share a DB *inside* a cell but never across; keep shared state off the critical path |
| **Deployment** | Cells double as deploy waves — a bad rollout ("colour") hits only part of the fleet |
| **Control plane** | Split control vs. data plane; *static stability* (the data plane keeps running when the control plane is down) |
| **Observability** | Each cell gets its *own* monitoring stack, so one cell going blind doesn't blind the rest |

The edge trick — **draining** — is the real workhorse. Slack's goal was to pull all traffic out of a failing AZ within five minutes, *without root-causing anything first.* As long as the damage is contained in one cell, you can mitigate before you understand. That's the superpower cells are supposed to give you.

That last row — isolating the *observability stack itself* — is where things get interesting, and it's where the rest of this post lives.

## Where it breaks, and what it costs

**Shared components are the obvious crack.** The router and lookup service are shared by *every* request by definition — GitLab treats its Topology Service as a five-nines, sub-minute-failover critical component for this reason. Any shared stateful dependency is the classic path for a failure to propagate outward until the whole request path degrades.

**Gray failures are the subtle crack.** Slack's motivating incident wasn't a clean outage — it was a flaky link between AZs where different components disagreed about whether the system was even healthy. Isolation is fuzzy exactly when you need it to be crisp.

**And independence has its own cost.** Fully autonomous cells can make *conflicting* decisions — decentralised traffic controllers have been shown to overload links by 30% because no one was coordinating. Isolation removes coordination, and coordination was doing something.

Then there's the bill. Running many cells multiplies everything you used to run once: infrastructure, operational toil, and — the part I care about most — **observability cost.**

This is the quiet reason the "cell" dimension is so often missing from telemetry:

- Time-series databases (Prometheus and friends) charge **per distinct series**. Every new label value multiplies your series count.
- At scale this is brutal: Uber's M3 held 6.6 **billion** series; Grafana Mimir needed ~7,000 CPU cores and 30 TiB of RAM for 1 billion active series. Coinbase's Datadog bill was reported at $65M for one year.
- So teams *drop* dimensions to survive — and "which cell / which customer" is exactly the kind of high-cardinality label that gets dropped.
- Columnar stores (ClickHouse and friends) flip the economics: cost scales with rows and bytes, not with label combinations. [That's part of why I've been nerding out on ClickHouse storage]({{ '/blog/what-i-learned-about-clickhouse-storage/' | relative_url }}).

## Here's the punchline: nobody is really watching

So how do operators verify isolation holds today? Mostly through **dashboards, drain drills and planned chaos experiments.** All useful. All *episodic.*

The gap that jumped out at me, after going through the research and the engineering write-ups:

- **No one continuously measures leakage.** I couldn't find a single source that measures, from live production traffic, how much traffic or how many errors actually cross a cell boundary.
- **The cell isn't a telemetry dimension by default.** Service-mesh metrics (Istio and the like) are keyed by *workload and namespace*, never by cell. The cell only exists in your telemetry if you can derive it from existing labels — or pay extra cardinality to add it.
- **The global dashboard is itself a shared dependency.** If your one central monitoring system goes down, every cell goes blind at once — the exact failure cells were supposed to prevent.

Put bluntly: the tool that should reveal isolation eroding is keyed by the wrong thing, is too expensive to key correctly, and is often a single point of failure in its own right.

## A reference architecture for cellular observability

The fix isn't exotic — every piece already exists in some company's blog post. What's missing is putting them together. So the paper ends with a synthesis: **make observability itself cellular.**

![Reference observability architecture for cellular systems: clients reach a thin cell router that sends each request to one cell; each cell holds its services, its own cell-local collector/TSDB/alerting and a columnar store for per-request rows; cells push to a platform plane (shared services, a global view with the traffic matrix and leakage ratio, and the control plane) by fan-out or async export, never a synchronous dependency; health and leakage feed back to routing.](/assets/cellular-observability-architecture.svg)

The principles behind the picture:

- **The observability plane is cellular too.** Each cell runs its own collector, storage and alerting. One cell's monitoring dying must not blind the others — and the global stack dying must not blind any cell.
- **The global view stays off the critical path.** You build fleet-wide views by *fanning out* queries to the cells or exporting asynchronously — never by making a live request depend on a central system. It's the same "static stability" idea applied to monitoring.
- **The cell is a first-class dimension of every signal.** Every metric, log and span carries the cell that produced it (and, for traffic, the *source and destination* cell). The cheap way is to make the cell derivable from labels you already have — e.g. one namespace per cell, so the mesh's namespace labels carry it for free.
- **Isolation is measured continuously, not just in drills.** From that same telemetry you can compute a **cell traffic matrix** `M` (rate from cell *i* to cell *j*), a **leakage ratio** `L` (share of all traffic that crosses a boundary), and an error-leakage indicator. Routing, shared services and replication create a *known, allow-listed* set of cross-cell edges. **Any other edge between cells is a regression** — and now you can alert on it.
- **Shared components are observed as shared.** The router, the lookup service, ID generators — they get their own telemetry, so when one fails you see *one fleet-wide event*, not a confusing storm of unrelated "cell incidents."
- **Storage is chosen so the cell dimension stays affordable.** Keep aggregated metrics (small — roughly the number of cells) in the TSDB; push per-request detail to a columnar store, so you can trace a leak back to the exact workload pair without blowing up your series count.

You can land this today on Kubernetes + Istio: one cell per namespace, turn `istio_requests_total` into `M` and `L` at query time, ship Envoy access logs through the OpenTelemetry Collector into a columnar store with computed cell columns, and query cells on demand for the global view. (I haven't production-tested this end to end — it's a proposal, not a benchmark.)

## Takeaways

- **Cells work, but the promise is partial.** Even the best designs keep a small set of shared components and cross-cell interactions. The goal isn't *zero* interaction — it's a *small, known, controlled* set.
- **Isolation erodes silently.** Every new service, route and shared dependency can add a cross-cell edge, and nothing is watching for it.
- **Your telemetry is keyed by the wrong thing.** Workload and namespace, not cell. Until the cell is a first-class dimension with a continuous leakage measure, you're verifying isolation with occasional fire drills.
- **Make observability cellular too** — local stacks, a global view off the critical path, the cell in every signal, leakage measured against an allow-list, and storage that keeps all of that affordable.

Cell-based architecture promises that a failure in one cell stays in that cell. Making observability cellular — with the cell as a first-class dimension and a continuous measure of leakage — is the step that would let us actually *verify* the isolation we're paying so much to build.

---

*Want the rigorous version? The full survey — search methodology, every table, and the complete bibliography — is on Zenodo: [Cell-Based Architectures and Their Observability: A Survey](https://doi.org/10.5281/zenodo.24697531). Questions or war stories about running cells? I'd love to hear them — [get in touch](mailto:jonathan.m.lucena@gmail.com).*
