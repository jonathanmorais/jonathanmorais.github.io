---
layout: post
title: "From GPUs to Tokens: Serving Models and Metering Inference as Token-as-a-Service on Bare Metal"

description: A field report on the inference layer of a bare-metal platform — slicing scarce GPUs in software with HAMi, autoscaling and consolidating nodes with Karpenter, serving models with vLLM and KServe, distributing fat model weights over Ceph, and metering it all as Token-as-a-Service.
image:
  path: /assets/og-part2-gpu-server.png
  width: 1200
  height: 630
  alt: "From GPUs to Tokens — a GPU server with a chart of GPU vs CPU peak compute"
---

*This is **Part 2** of a series on running a bare-metal Kubernetes platform at scale. [Part 1]({{ '/blog/from-bare-metal-to-programmable-infrastructure/' | relative_url }}) built the programmable physical substrate — a Dell PowerEdge fleet driven over Redfish, Kamaji-hosted control planes, worker lifecycles managed by Cluster API and Metal3, and Ceph underneath it all. This part is about what rides on the GPU pool: serving models to the Digital Twin platform, scheduling scarce accelerators, distributing fat model weights over Ceph, and metering the whole thing as Token-as-a-Service. As before, every number comes from a representative build — treat them as illustrative engineering assumptions, not measured benchmarks or an SLA.*

Part 1 ended with a pool of GPU nodes sitting in the fleet: reachable over Redfish, carrying an approved `gpu-v1` hardware profile, recyclable in ~10 minutes like any other worker. That's **capacity, not a product**.

A Digital Twin that wants to run a failure-prediction model on a vibration stream — or let a plant operator ask *"why did line 3 slow down last night?"* in plain language and get an answer grounded in the twin's telemetry — does not want a GPU node. It wants an endpoint it can POST to, latency it can trust, and a bill that makes sense at the end of the month.

The gap between *"we own 48 GPUs"* and *"twenty facilities consume inference without stepping on each other"* is everything in this post. And it's a different kind of hard than Part 1. Provisioning metal is a *lifecycle* problem. Serving models is a *scarcity-and-accounting* problem.

It helps to know where this sits on the map. In Sanjay Basu's *Private Data Center: Build and Operate GPU Clusters*, the 2-to-64-GPU range is the "sweet spot ... where most engineers operate" — large enough to do serious work, small enough that a team of two or three can hold the whole thing in their heads.[^basu] Our ~48-accelerator pool lands squarely inside it. Basu also marks the operational line we're standing on: somewhere around 16 GPUs a cluster stops being a solo effort and becomes the charge of a small platform team — which is precisely the seat this series is written from. And he's blunt about what this range is *not*: no trillion-parameter pre-training, no 100,000-GPU synchronous jobs, no negotiating substation interconnects with a utility. The problems that remain are "more mundane and, in my experience, more interesting" — fitting a model into 80 GB a card, deciding how to slice a GPU, choosing what to pack where. This post is a field tour of exactly those problems, from the silicon to the invoice.

> **The goal is not to schedule pods onto GPUs. It is to turn a pool of scarce, expensive accelerators into a multi-tenant service metered in tokens — where a model is an artifact you distribute, a GPU is a resource you slice, and an inference request is a billable event.**

Let's build that up, from the silicon to the invoice.

## The GPU is not a CPU with more FLOPS

The last decade of hardware explains why this layer exists at all: GPU peak throughput pulled an order of magnitude ahead of server CPUs and never gave the lead back.

![A log-scale line chart of theoretical peak single-precision throughput in GFLOP/sec from 2007 to 2016, comparing Intel Xeon CPUs, NVIDIA GeForce GPUs, AMD Radeon GPUs and Intel Xeon Phi accelerators. Both GPU vendors climb from roughly 500 GFLOP/sec to several thousand and sit about ten times above the CPUs for most of the period; Intel Xeon CPUs rise slowly from about 100 to roughly 1,500 GFLOP/sec; Intel Xeon Phi appears from 2013. Recreated after Karl Rupp's CPU/GPU/MIC data.](/assets/gpu-cpu-flops-over-time.svg)

*Theoretical peak single-precision throughput, 2007–2016 — GPUs opened and held a roughly 10× lead over server CPUs. That gap is the whole reason this platform exists: that much compute, concentrated in scarce and expensive cards, is worth building a system to **recover** rather than scatter. Chart recreated after Karl Rupp, [CPU, GPU and MIC Hardware Characteristics over Time](https://www.karlrupp.net/2013/06/cpu-gpu-and-mic-hardware-characteristics-over-time/); CPU figures are per socket.[^rupp]*

Everything downstream follows from four ways a GPU refuses to behave like the CPU workers from Part 1:

- **It's scarce and expensive.** In a representative build the GPU pool is ~12 **R760** nodes carrying **4 accelerators each — ~48 GPUs total**, against ~84 CPU worker nodes. A single accelerator can cost more than the server around it, and production traces of large GPU clusters show accelerators sitting badly underused — which is why idle GPU time, not idle CPU, is the most expensive waste in the platform.[^mlaas]
- **It's indivisible by default.** Ask Kubernetes for `nvidia.com/gpu: 1` and you get the *whole card*, exclusively, even if your model uses a tenth of it.[^nvdp] Yet in production most tasks request *less* than a full GPU,[^mlaas] so a twin's small anomaly-detection model can strand a five-figure accelerator.
- **Its working set is enormous.** A 70-billion-parameter model such as Llama 2 70B is ~140 GB in fp16 — two bytes a parameter[^llama] — and that's *before* the key-value cache that holds attention state for every in-flight request. Basu works this exact serving case: 140 GB won't fit on one 80 GB card, so even plain *inference* on a 70B model has to spread it across two-to-four GPUs.[^basu] And that weight has to be *on the GPU* before it serves a single token — it came from somewhere. The "image pull" problem from Part 1 reappears, two orders of magnitude larger.
- **Topology matters.** Two GPUs linked by NVLink talk far faster than two across a PCIe root complex or a NUMA boundary,[^nvlink] and production schedulers deliberately reserve NVLink-connected cards for the multi-GPU jobs that need them.[^mlaas] A multi-GPU model placed carelessly runs slow for reasons `kubectl` will never show you.

So the inference layer is really four sub-problems stacked on the GPU pool: **share** a card, **schedule** the pool, **serve** the models, and **distribute** their weights. Then one more that pays for all of it: **meter** the result.

## Making one GPU serve many: HAMi software vGPU

The first job is defeating indivisibility. Basu describes inference clusters as "wide and shallow, with many small replicas" rather than a few large ones with deep model parallelism.[^basu] Our twin workload is wider still — dozens of small per-facility models, most needing a fraction of a card — so the whole-card unit Kubernetes hands out is the opposite of the shape we want. The **NVIDIA GPU Operator**[^gpuop] still installs the driver and the **device plugin** that advertises GPUs to the kubelet — but ask for `nvidia.com/gpu: 1` and you get the whole card, even for a model that uses a tenth of it. To reclaim the stranded rest, the platform leans on **HAMi** — Heterogeneous AI Computing Virtualization Middleware, a CNCF incubating project — which slices a physical GPU *in software*:[^hami]

- **Memory isolation.** A container asks for, say, `nvidia.com/gpumem: 4000` (MiB). HAMi enforces that cap with an in-container CUDA-interception library, so the container OOMs at *its own* limit instead of trampling a neighbor. Many pods now share one card, each fenced to its slice of VRAM.
- **Core limiting.** It can also cap each container's share of the GPU's compute cores (`gpucores`), so one pod can't monopolize the SMs.
- **No special silicon, any vendor.** HAMi slices ordinary GPUs — it doesn't need MIG-capable hardware — and supports several accelerator vendors, so a mixed fleet gets sliced uniformly.
- **A GPU-aware scheduler.** HAMi ships a scheduler extender that bin-packs GPU requests and places pods topology-aware instead of spreading them blindly.

| Approach | Isolation | Hardware | Trade-off |
|---|---|---|---|
| **HAMi software vGPU** *(our default)* | Per-container memory cap + core limit, in software | Any GPU | Reclaims stranded VRAM across a mixed fleet; the fence is software, not hardware |
| **MIG** (Multi-Instance GPU) | Hardware-fenced SMs + memory per instance | MIG-capable only | Strongest fault isolation; coarse (≤7 slices), needs the right silicon |
| **Plain time-slicing** | None — shared memory, timed context switch | Any GPU | Densest and simplest; a noisy neighbor can starve or OOM everyone |

![Two ways to allocate one physical GPU, side by side. On the left, the default: a pod that asks for one GPU gets the whole card and uses a fraction of it, leaving most of the accelerator stranded but still billed. On the right, HAMi software vGPU: several pods share the same card, each given a hard GPU-memory cap and a compute-core limit enforced in software, so the card does far more useful work and a container that overruns OOMs only in its own slice.](/assets/gpu-sharing-hami.svg)

The default is **HAMi**, because the win isn't exotic hardware — it's *recovering capacity you already own*. A small anomaly-detection model that needs 4 GB no longer strands a whole accelerator; the card serves it alongside several others. Where a tenant needs strict *fault* isolation and not just a memory cap, HAMi can back that slice with hardware **MIG**[^mig] on the nodes that support it — software slicing by default, hardware partitioning where it earns its keep.

And Part 1's discipline still pays off: the sharing policy — HAMi's device config, the pinned driver and firmware baseline, which nodes expose MIG — is part of the `gpu-v1` hardware profile in Git, reconciled onto the metal exactly like every other server attribute. A GPU node's *shape* is declared, not configured by hand on a 3 a.m. call.

## Scheduling and autoscaling: recover capacity, don't buy it

Slicing reclaims capacity *within* a card. The next lever reclaims it *across the fleet* — and it reframes the whole problem. When GPUs are the most expensive thing you own, the question is never "how do we buy more?" but "how little can we run hot?" Two mechanisms answer it, and the default Kubernetes scheduler — which treats a GPU as an opaque integer and spreads pods to balance load — is neither of them:

- **HAMi's scheduler packs workloads onto slices.** Instead of spreading pods thin, it bin-packs GPU requests, consolidating many tenants' models onto fewer physical cards and keeping whole nodes empty.
- **Karpenter[^karpenter] autoscales the GPU nodes themselves.** It watches pending GPU pods and provisions just enough capacity to fit them — here by driving the Cluster API / Metal3 loop from Part 1, so "add a GPU node" bottoms out in a Redfish power-on against a PowerEdge. Just as important, it **consolidates**: when demand falls it drains and powers down underused GPU nodes, handing that metal back to the pool.

Pack tight with HAMi, then scale the node count to match with Karpenter, and the costliest waste there is — an idle accelerator — gets powered off instead of billed. In a representative build that discipline is the gap between buying for *peak* and buying for *packed average*: on the order of **~70% fewer GPUs for the same served throughput** — the same magnitude of saving that GPU-sharing deployments report in production.[^mlaas][^haminio] That's what turns "recover, don't buy" from a slogan into a budget line.

It's also what makes *owning* the metal pay at all. Basu puts the break-even for buying over renting at keeping the cluster busy for more than 18-to-24 months of sustained use[^basu] — a bar you clear only by running the pool hot. On-prem economics reward high, steady utilization; packing with HAMi and consolidating with Karpenter is how you manufacture that utilization instead of waiting for it. Buy for the packed average, keep it busy, and the capital decision from Part 1 earns out.

Two things packing alone doesn't solve, worth naming:

- **Fair-share across tenants.** Quotas bound each tenant's steady-state slice of the pool; work above quota runs only on borrowed idle capacity and is preemptible the moment the owner returns. Facility 7's overnight batch simulation can use most of the fleet at 3 a.m. and give it back by morning.
- **Gang scheduling for multi-GPU models.** A model sharded across 4 GPUs needs *all four at once or none*; start it with three and you've deadlocked a tenant and stranded three cards. HAMi places single-GPU and fractional work well, but for all-or-nothing multi-GPU jobs you add a gang-capable scheduler such as **Volcano**.[^volcano]

## Serving the models: runtime and autoscaling

With a slice allocated, something has to actually run the model. Two layers do it:

- **The inference runtime.** For LLM-style workloads, **vLLM** — its PagedAttention and **continuous batching** keep the GPU busy by merging requests from many callers into one rolling batch instead of processing them one at a time.[^vllm] (That iteration-level batching was introduced by Orca.[^orca]) For the twin's mixed bag of classical models (vibration classifiers, forecasters), **NVIDIA Triton**, which serves ONNX/TensorRT/PyTorch behind one API.[^triton] Why the batcher matters so much is physics. Basu splits the forward pass into a compute-bound *prefill* over the whole prompt and a memory-bandwidth-bound *decode* that emits one token at a time,[^basu] and it's that decode phase — one token, then the next — that leaves the GPU starved unless a batcher is feeding it many requests at once. vLLM, Triton and TGI are the stacks built to do this; throughput on a GPU is won or lost there.
- **The serving control plane.** **KServe**[^kserve] wraps each model as an `InferenceService`: a declarative object (model URI, runtime, min/max replicas, autoscaling target) that — pleasingly — reconciles exactly like the `Cluster` and `Machine` objects from Part 1. The platform is still one big reconciliation loop; we've just pointed it at models.

Autoscaling is where GPU economics bite hardest. **Scale-to-zero** is enormously tempting: 20 facilities don't all run every model at once, and parking idle `InferenceService`s frees cards for someone else. But scaling a GPU model from zero isn't scaling a web server from zero — it's the cold-start problem, and it's severe enough to deserve its own section, because it's really a *storage* problem in disguise.

## Model distribution: the fat-weights problem

Scaling a model from zero means: schedule a GPU slice, pull **140 GB** of weights, load them onto the accelerator, warm the runtime. The pull dominates, and if those 140 GB come from the public internet or a registry across a slow link, cold start is measured in *many minutes* — unacceptable when an operator is waiting on an answer.

Basu makes the same point from the operator's chair: the storage tier is "touched far less often than people new to this assume, but when it is touched, it can stall the whole cluster."[^basu] A cold start is exactly that touch — rare per request, ruinous when it lands on someone's hot path. So you engineer the touch out.

This is the same insight that made bare-metal workers cheap to recycle in Part 1: **don't put the heavy, slow-to-move thing on the node.** There, data lived in Ceph so a worker could be wiped in ~10 minutes. Here, *model weights* live in Ceph so a serving pod can start fast and anywhere:

- **Ceph RGW (S3-compatible object)**[^ceph] is the **model registry** — the system of record for versioned weights. Part 1 foreshadowed exactly this use of object storage. A model is just another artifact, content-addressed and immutable per version.
- **A node-local NVMe cache** on each GPU node holds recently served models. The *first* pull of a model onto a node crosses the fast internal storage network from Ceph; every subsequent cold start on that node is a local NVMe read.
- **Warm pools** keep the hottest models (the ones every facility hits) pinned at a minimum replica count, so their path never includes a cold start at all.

The result is a tiered story: pinned-warm for the hot models, warm-cache NVMe for the recently-used, and cold-from-Ceph for the long tail — with weights served over the cluster's own fast storage fabric rather than the internet. Cold start on a cached node drops to the order of a model *load*, not a model *download*. The economic point stands: because weights never permanently belong to a node, the scheduler is free to pack, preempt and recycle GPU slices aggressively.

## Token-as-a-Service: metering inference as a product

Everything so far makes inference *run*. None of it makes inference a *service*.

This is where Basu's book and this post part ways. His definition of success ends at a *working cluster* — one that serves reliably under real load, with observability good enough to catch a sick run inside an hour.[^basu] That's necessary, and it's hard, but it's the floor, not the product: a working cluster still exposes raw model endpoints and says nothing about *which* tenant may call them, how much they've used, or what they owe. Turning the cluster into a service is the step past where the operator's manual stops.

Twenty facilities sharing 48 GPUs need the three things any multi-tenant service needs — identity, limits, and a bill — and for inference the natural unit of all three is the **token**.

So in front of every model sits a **gateway** (an API gateway / LLM proxy such as Envoy with an inference filter, or LiteLLM-style routing) that turns raw model endpoints into a metered product:

- **Authenticate and route** per tenant — Facility 7's key reaches Facility 7's models and quota, nothing else.
- **Rate-limit and enforce quotas** — in tokens-per-minute and concurrent requests, so one caller can't drain the pool.
- **Count tokens** — input and output — on every request, because that's the billable event.
- **Emit a metering event** — `{tenant, model, input_tokens, output_tokens, gpu_ms, timestamp}` — onto a stream, off the request's critical path.

![The Token-as-a-Service metering path. An inference request enters the gateway, which authenticates the tenant, checks quota, forwards to the model and counts input and output tokens. For each request it emits a metering event onto a stream; a lightweight aggregator rolls events up and lands them in ClickHouse, which backs both per-tenant usage dashboards and the billing and quota system. The hot request path never blocks on the billing path.](/assets/token-metering-pipeline.svg)

Those events are a classic high-volume, append-only, aggregate-heavy analytics workload — which is precisely what [ClickHouse is built for]({{ '/blog/what-i-learned-about-clickhouse-storage/' | relative_url }}).[^clickhouse] Metering events land in ClickHouse; per-tenant usage rollups, cost dashboards, and the monthly bill are all just queries over that table. **Prometheus**[^prometheus] still watches the operational side — GPU utilization, queue depth, time-to-first-token — but operational metrics and billing records are deliberately kept in separate systems with separate retention and accuracy requirements. You do not bill a customer off a counter that was designed to be lossy under load.

The critical design rule mirrors Part 1's separation of hardware health from Kubernetes draining: **the billing path must never be a synchronous dependency of the inference path.** It's the same shape Basu praises in a well-built cluster, where the orchestrator "stays out of the per-step data path during normal operation" and is involved only at job start, restart and failure.[^basu] Metering, like orchestration, is control-plane work — keep it off the hot path. Metering is fire-and-forget onto a stream. If the billing pipeline falls over, inference keeps serving and events buffer — you reconcile later. The alternative, blocking a plant operator's query on a billing write, trades the whole platform's reliability for accounting convenience. Never make that trade.

## Multi-tenancy and blast radius, again

Part 1 partitioned the management plane into **cells** so one bad day stayed local. The GPU layer inherits the same discipline, and adds a failure mode of its own: the **noisy neighbor on shared silicon.**

- **GPU isolation is a deliberate choice, not a default.** HAMi hard-caps each container's GPU memory, so one tenant's allocation blowup OOMs *that* container, not its neighbors on the same card. That fence is software, though — a tenant that also needs *fault* isolation gets its slice backed by hardware **MIG** on the nodes that support it. Plain time-slicing offers no fence at all, so it never crosses a tenant boundary. Choosing the isolation mechanism *is* choosing the blast radius on shared silicon.
- **GPU pools are scoped per cell.** A cell owns its slice of the ~48 GPUs, its own scheduler quotas, its own serving control plane. A scheduler bug or a bad model rollout is bounded to that cell's tenants, exactly as a bad Metal3 reconcile was in Part 1.
- **Fair-share with preemption keeps it honest.** Quotas bound the *steady state*; preemptible borrowing uses idle capacity without letting a borrower hold it against the owner. The pool stays busy and no tenant can quietly annex it.

This is the same question the [cell-based architecture]({{ '/blog/cell-based-architectures-and-their-observability-a-survey/' | relative_url }}) work kept returning to — *is the isolation actually holding?* — now asked of a resource that is physically shared at the hardware level. The honest answer requires per-cell, per-tenant telemetry on GPU memory, utilization and preemption, not a single shared dashboard that averages the truth away.

## The whole inference layer, end to end

Put the five sub-problems together and the GPU side of the platform stacks up like this — requests and tokens flowing down, weights and metering flowing to the side:

![A layered architecture for the inference platform riding on the GPU pool. At the top, the Digital Twin platform's facilities send inference requests. Below them, the Token-as-a-Service gateway handles authentication, per-tenant routing, rate limits, quotas and token counting, and taps a metering stream out to a ClickHouse-backed billing and usage store. Beneath the gateway, a model-serving layer (KServe with vLLM and Triton, continuous batching, autoscaling) pulls model weights from a Ceph object-storage model registry on the side. Below that, a scheduling and autoscaling layer packs GPU slices with HAMi and right-sizes the GPU node count with Karpenter. At the base sits the GPU pool: about twelve R760 nodes carrying roughly forty-eight accelerators, sliced in software with HAMi.](/assets/gpu-inference-architecture.svg)

Basu teaches a cluster by tracing one iteration through its diagram — "trace a single step ... and you have walked through almost everything."[^basu] For an inference platform the unit isn't a training step; it's a single billable request. Trace one end to end and you've walked through almost everything here:

1. A facility POSTs a prompt to its model endpoint with its tenant key.
2. The **gateway** authenticates it, checks the tenant's quota, and forwards the request.
3. KServe is already serving the model (warm), or scales it up — pulling weights from the **node's NVMe cache**, or from **Ceph RGW** on a true cold start.
4. **HAMi** had placed that serving pod on an appropriate slice — a software vGPU sized to the model, memory-capped and core-limited — and **Karpenter** had already provisioned the node to fit it.
5. **vLLM** merges the request into its continuous batch; the GPU generates tokens; the first token streams back in well under a second on a warm path.
6. The gateway **counts input and output tokens** and fires a metering event onto the stream — without blocking the response.
7. That event lands in **ClickHouse**; by month's end it's a line on the facility's bill.

No one touched a GPU. The whole thing was a prompt in, tokens out, and an accounting record on the side — which is exactly what "Token-as-a-Service" has to mean to be a product and not a pile of expensive cards.

## Takeaways

- **Owning GPUs isn't a service.** The valuable, hard part is turning a pool of scarce accelerators into something tenants consume by the token, with identity, limits and a bill — not handing out whole cards and hoping.
- **Defeat indivisibility, then recover across the fleet.** HAMi slices a card in software so stranded VRAM serves real work; Karpenter packs that work onto fewer nodes and powers the rest down. The costliest waste is an idle accelerator, so you buy for the packed average, not the peak — on the order of ~70% fewer GPUs for the same throughput.
- **The default scheduler is the wrong brain for GPUs.** HAMi bin-packs slices, Karpenter right-sizes the node count and consolidates idle metal, and a gang scheduler like Volcano covers multi-GPU — placement, fair-share and preemption that `nvidia.com/gpu: 1` and plain kube-scheduler can't express.
- **Cold start is a storage problem.** Fat model weights belong in Ceph, cached on node-local NVMe, with the hottest models pinned warm — the same "don't put the heavy thing on the node" move that made bare-metal workers cheap to recycle in Part 1.
- **Meter off the critical path.** Token counting emits fire-and-forget events into ClickHouse; the billing pipeline is never a synchronous dependency of inference. Reliability beats accounting convenience, every time.
- **Separate ops metrics from billing records.** Prometheus for utilization and latency; a durable analytics store for the tokens you charge for. Don't bill off a counter built to be lossy.
- **The platform is still one reconciliation loop.** An `InferenceService` reconciles like a `Cluster`; a `gpu-v1` profile reconciles like any BIOS attribute. The inference layer didn't change the shape of the platform — it just gave the loop GPUs and models to converge on.
- **This is the 2–64 GPU sweet spot, productized.** Basu's envelope — dozens of accelerators, a small platform team, inference as wide-and-shallow replicas — is the floor this post builds on. His book gets you a *working* cluster; Token-as-a-Service is the layer that turns it into something a facility can buy by the token.

Part 1's objective was a programmable substrate that keeps producing isolated clusters without anyone touching a rack. Part 2's is the layer that makes the most expensive part of that substrate *earn its keep* — scarce accelerators turned into a metered service, where a pull request still provisions metal, and now a prompt produces tokens and a line on an invoice.

---

*Questions, corrections, or war stories about running GPUs and inference on bare metal at scale? [Get in touch]({{ '/blog/' | relative_url }}).*

## References

The mechanisms and empirical claims above trace to the sources below. The representative build's specific figures — node counts, ~48 GPUs, the ~70% saving, sub-second latencies — are illustrative engineering assumptions, not measurements from a single system.

[^basu]: Sanjay Basu, *Private Data Center: Build and Operate GPU Clusters*, Manning Publications (liveBook), chapter 1. The framing source for this post: the 2-to-64-GPU "sweet spot" and its small-team operational class (solo below ~16 GPUs, a platform team of 2–3 above it); that cloud-rented and on-premises clusters are nearly identical above the operating system; the own-versus-rent break-even at roughly 18–24 months of sustained use; the wide-and-shallow shape of inference clusters and the compute-bound prefill / memory-bandwidth-bound decode split of the forward pass; the ~140 GB footprint of a 70B model in BF16 (before the KV cache) and its two-to-four-GPU serving placement; that the storage tier, though rarely touched, can stall a whole cluster; and the orchestrator staying out of the per-step data path during normal operation.

[^rupp]: Karl Rupp, *CPU, GPU and MIC Hardware Characteristics over Time*, 2013 (peak-performance data updated through 2016). <https://www.karlrupp.net/2013/06/cpu-gpu-and-mic-hardware-characteristics-over-time/>

[^mlaas]: Qizhen Weng et al., *MLaaS in the Wild: Workload Analysis and Scheduling in Large-Scale Heterogeneous GPU Clusters*, USENIX NSDI 2022. A two-month trace of 6,742 GPUs on Alibaba's PAI platform documents low GPU utilization, that most tasks request less than one GPU, and that business-critical multi-GPU jobs rely on NVLink-connected cards. <https://www.usenix.org/conference/nsdi22/presentation/weng>

[^nvdp]: NVIDIA, *Kubernetes Device Plugin for NVIDIA GPUs*. GPUs are advertised and requested as whole integer units; they are not oversubscribed or shared by default. <https://github.com/NVIDIA/k8s-device-plugin>

[^llama]: Hugo Touvron et al., *Llama 2: Open Foundation and Fine-Tuned Chat Models*, 2023 (70B-parameter variant). At two bytes per parameter (fp16), 70B parameters ≈ 140 GB of weights. arXiv:2307.09288. <https://arxiv.org/abs/2307.09288>

[^nvlink]: NVIDIA, *NVLink and NVSwitch* — high-bandwidth GPU-to-GPU interconnect, substantially faster than PCIe between accelerators. <https://www.nvidia.com/en-us/data-center/nvlink/>

[^gpuop]: NVIDIA, *GPU Operator documentation* — deploys the driver and device plugin and manages GPU sharing modes (time-slicing, MPS, MIG) on Kubernetes. <https://docs.nvidia.com/datacenter/cloud-native/gpu-operator/latest/index.html>

[^hami]: HAMi — *Heterogeneous AI Computing Virtualization Middleware*, a CNCF project (incubating since 2026; formerly k8s-vGPU-scheduler). Its in-container HAMi-core component intercepts the CUDA driver to enforce hard per-container GPU-memory and compute limits across multiple accelerator vendors. <https://github.com/Project-HAMi/HAMi>

[^haminio]: CNCF case studies on GPU sharing with HAMi — NIO (autonomous-driving clusters: higher utilization and fewer GPU-hours) and DaoCloud (per-card utilization averaging over 80%). <https://www.cncf.io/case-studies/nio/> · <https://www.cncf.io/case-studies/daocloud/>

[^mig]: NVIDIA, *Multi-Instance GPU (MIG) User Guide* — partitions a supported GPU into up to seven hardware-isolated instances, each with dedicated compute and memory. <https://docs.nvidia.com/datacenter/tesla/mig-user-guide/index.html>

[^karpenter]: *Karpenter* — Kubernetes node autoscaler that provisions capacity just-in-time for pending pods and consolidates/deprovisions underused nodes. <https://karpenter.sh/docs/concepts/disruption/>

[^volcano]: *Volcano* — CNCF batch scheduler for Kubernetes, providing gang scheduling for multi-pod / multi-GPU jobs. <https://volcano.sh/>

[^vllm]: Woosuk Kwon et al., *Efficient Memory Management for Large Language Model Serving with PagedAttention*, ACM SOSP 2023. PagedAttention plus continuous batching raise serving throughput 2–4× at equal latency. arXiv:2309.06180. <https://arxiv.org/abs/2309.06180>

[^orca]: Gyeong-In Yu et al., *Orca: A Distributed Serving System for Transformer-Based Generative Models*, USENIX OSDI 2022. Introduces iteration-level scheduling and selective batching — the basis of what serving systems now call continuous batching. <https://www.usenix.org/conference/osdi22/presentation/yu>

[^triton]: NVIDIA, *Triton Inference Server* — multi-framework (TensorRT, ONNX, PyTorch, …) model serving with dynamic batching. <https://github.com/triton-inference-server/server>

[^kserve]: *KServe* — Kubernetes-native model-inference platform; its `InferenceService` custom resource declares model, runtime and autoscaling, including scale-to-zero via Knative. <https://kserve.github.io/website/>

[^ceph]: *Ceph Object Gateway (RADOS Gateway / RGW)* — S3- and Swift-compatible object storage on a Ceph cluster. <https://docs.ceph.com/en/latest/radosgw/>

[^clickhouse]: *ClickHouse documentation* — column-oriented OLAP database built for high-ingest, append-only, aggregate-heavy analytics. <https://clickhouse.com/docs/en/intro>

[^prometheus]: *Prometheus* — time-series monitoring and alerting system for operational metrics. <https://prometheus.io/docs/introduction/overview/>
