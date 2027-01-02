← [4. Reference Architectures and Well-Architected Reviews](ch04-reference-architectures-and-well-architected-reviews.md) · [Contents](../../README.md) · [6. Kubernetes Platform Architecture](ch06-kubernetes-platform-architecture.md) →

<a id="sec-choosing-compute"></a>

# 5. Choosing Compute

Code needs somewhere to run, and clouds offer many choices: virtual machines, bare metal servers, containers on managed platforms, serverless functions, microVMs and WebAssembly runtimes. Each fits some workloads and fails others. This chapter describes the main compute options, their strengths and their limits. It closes with a decision method and the retailer choosing compute for six workloads in its third migration wave.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A new component needs a runtime and the team defaults to what it used last time.
> - Costs of a compute platform rise faster than its load.
> - A workload has cold-start, duration or hardware needs that its runtime cannot meet.
> - Teams must run untrusted or generated code safely.
> - The enterprise wants fewer compute platforms with clear rules for each.

> [!TIP]
>
> ### Key Takeaway
>
> Compute options trade control against operational work and cost shape. Virtual machines give full control; managed containers give portable packaging with little operations; functions give event-driven scaling and billing per use. MicroVMs and WebAssembly add strong isolation and fast starts for special cases. A short decision method picks the option per workload and keeps the number of platforms small.

<a id="sec-virtual-machines-and-bare-metal"></a>

## 5.1 Virtual Machines and Bare Metal

Virtual machines remain the most general compute option. This section describes when to use them, how to size them and when bare metal is needed. <a href="#fig-5-1">Figure 5.1</a> shows the control and the operational work that virtual machines and bare metal bring.



<a id="fig-5-1"></a>

![Virtual machines and bare metal: full control with full operational work](../../assets/diagrams/rendered/ch05-vms.png)

*Figure 5.1: Virtual machines and bare metal: full control with full operational work*



<a id="sec_5_1_1"></a>

### 5.1.1 Virtual Machines

**Definition.** A virtual machine is a computer emulated by a hypervisor on shared hardware, with its own operating system.

**Purpose.** It runs almost any software with the control of a physical server.

**What it includes.** Families of sizes for general, compute, memory and storage needs. Images, built from the enterprise’s standard base images. Disks and snapshots. Scaling groups that add and remove machines. Placement across zones. Spot or preemptible capacity at lower prices.

**Why it is needed.** Virtual machines fit software that needs a full operating system, server-based licences or special agents. They leave patching, scaling and recovery to the customer, which a platform team must automate.

<a id="sec_5_1_2"></a>

### 5.1.2 Sizing Virtual Machines

**Definition.** Sizing virtual machines is choosing the family and size that match a workload’s CPU, memory, storage and network needs.

**Purpose.** It avoids paying for idle capacity or suffering from shortages.

**What it includes.** Measurements of current use, not allocated sizes. Peaks and headroom (Chapter 2). Families matched to the workload’s bottleneck. Newer generations, which usually cost less per unit of work. Regular rightsizing based on use (<a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a>).

**Why it is needed.** Migrated servers are usually oversized, because on-premises sizes were set for five years of growth. Rightsizing after migration often cuts compute cost by a quarter or more.

<a id="sec_5_1_3"></a>

### 5.1.3 Scaling Groups and Immutable Machines

**Definition.** Scaling groups and immutable machines are the practice of running identical machines from images, replaced rather than changed.

**Purpose.** They bring automation and reliability to virtual machines.

**What it includes.** Images built by pipelines from standard base images. Machines that are never patched in place but replaced. Scaling groups across zones. Health checks that replace failed machines. Configuration from code at start time.

**Why it is needed.** Immutable machines remove drift and make recovery a matter of starting new instances. Machines patched by hand become unique and fragile.

<a id="sec_5_1_4"></a>

### 5.1.4 Bare Metal Servers

**Definition.** Bare metal servers are whole physical servers rented from a provider without a hypervisor shared with others.

**Purpose.** They serve workloads that need direct hardware access, special licences or the most predictable performance.

**What it includes.** Licences tied to physical cores. Software that cannot run virtualized. Nested virtualization or custom hypervisors. Hardware features such as specific accelerators or local disks. Dedicated hosts, a middle option that keeps virtualization on hardware reserved for one customer.

**Why it is needed.** Bare metal and dedicated hosts suit a few workloads with licence or hardware reasons. They cost more and scale slowly, so they need a clear justification.

<a id="sec_5_1_5"></a>

### 5.1.5 Spot and Preemptible Capacity

**Definition.** Spot and preemptible capacity is spare provider capacity sold at a discount that the provider can reclaim at short notice.

**Purpose.** It lowers the cost of work that can tolerate interruption.

**What it includes.** Discounts that can be large but vary. Interruption notices of seconds to minutes. Workloads that checkpoint or retry, such as batch jobs, tests and stateless workers. Mixed groups of spot and on-demand machines. Capacity that may be scarce at busy times.

**Why it is needed.** Spot capacity suits flexible work well. A service that must answer users cannot rely on it alone.

**Example.** In wave 3 the retailer kept three components on virtual machines for licence reasons. The database cluster with core-based licences ran on dedicated hosts with the enterprise’s own licences. The *Enterprise Cloud Strategy Handbook*, <a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a> (Business Cases, Contracts and Licensing), explains why.

> [!WARNING]
>
> ### Common Pitfall
>
> Pets in the cloud. A team migrates servers and keeps patching them by hand. Two years later nobody can rebuild them, and a failed disk causes a two-day outage. Use images and replace machines rather than repair them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when a component should run on virtual machines.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | When software needs a full operating system or server licences | Packaged software, legacy components | Works with anything; most operational work |
> | As a transition step before containers | Migration under time pressure | Fast move; second migration needed |
> | Never for new components | Teams with mature container platforms | Simpler estate; some software excluded |

<a id="sec-containers-and-managed-services"></a>

## 5.2 Containers and Managed Container Services

Containers package code with its dependencies and run it consistently anywhere. This section describes container runtimes and the managed services that run them. <a href="#fig-5-2">Figure 5.2</a> orders the ways to run containers, from serverless containers to full Kubernetes.



<a id="fig-5-2"></a>

![Ways to run containers, from serverless containers to full Kubernetes](../../assets/diagrams/rendered/ch05-containers.png)

*Figure 5.2: Ways to run containers, from serverless containers to full Kubernetes*



<a id="sec_5_2_1"></a>

### 5.2.1 Containers

**Definition.** A container is a packaged application with its dependencies, run in isolation on a shared operating system kernel.

**Purpose.** It makes software portable and consistent from build to production.

**What it includes.** Images built from standard container base images. Registries that store and scan images. A runtime that isolates processes. Resource limits for CPU and memory. Short-lived instances that are replaced rather than changed.

**Why it is needed.** Containers share the host’s kernel, so their isolation is weaker than that of virtual machines. That is acceptable for trusted code and a concern for untrusted code (see MicroVMs below).

<a id="sec_5_2_2"></a>

### 5.2.2 Serverless Containers

**Definition.** Serverless containers run container images on demand without the customer managing servers or clusters, often scaling to zero when idle.

**Purpose.** They give container packaging with the operational simplicity of functions.

**What it includes.** Services that run a container per request or per instance. Scaling on requests or events. Billing for time used. Limits on request duration, memory and instance count. Revisions and traffic splitting.

**Why it is needed.** Serverless containers suit web services and APIs with variable load. Long-running, stateful or very high-throughput workloads may fit better on a managed container service or Kubernetes.

<a id="sec_5_2_3"></a>

### 5.2.3 Managed Container Services

**Definition.** Managed container services run long-lived container tasks and services on infrastructure the provider manages, without a Kubernetes cluster.

**Purpose.** They offer simpler operations than Kubernetes for teams that do not need its features.

**What it includes.** Task and service definitions. Integration with load balancers, secrets and logging. Capacity on provider-managed servers or the customer’s machines. Scaling rules. Fewer extension points than Kubernetes.

**Why it is needed.** Managed container services cover many solutions with less to learn and run. Teams move to Kubernetes when they need its scheduling, extension or portability features (Chapter 6).

<a id="sec_5_2_4"></a>

### 5.2.4 Container Isolation and Security

**Definition.** Container isolation and security are the measures that limit what a container can reach and do.

**Purpose.** They contain the damage when code in a container is compromised.

**What it includes.** Non-root users and read-only file systems. Minimal base images, rebuilt often. Limits on system calls and capabilities. Network policies. Workload identities instead of stored keys. The *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security), covers controls.

**Why it is needed.** Default container settings are permissive. Hardened defaults belong in the platform, so that every team gets them without effort.

<a id="sec_5_2_5"></a>

### 5.2.5 Market Examples of Managed Container Services

**Definition.** Market examples of managed container services are current products that run containers without a customer-run Kubernetes cluster.

**Purpose.** They help architects identify options to evaluate.

**What it includes.** Criteria: scaling to zero, request duration limits, network integration, regions and pricing model. Examples follow.

**Why it is needed.** Services differ mainly in limits and integration with the provider’s other services. Check limits against the workload’s needs.

<a id="tbl-5-1"></a>



Table 5.1: Market examples of serverless and managed container services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Serverless containers | <span data-product="azure-container-apps">Azure Container Apps</span>, <span data-product="google-cloud-run">Google Cloud Run</span>, <span data-product="knative">Knative</span> | Scale to zero, request limits and event sources differ; Knative runs on any Kubernetes cluster |
| Managed container services | <span data-product="amazon-ecs">Amazon ECS</span> with <span data-product="aws-fargate">AWS Fargate</span>, <span data-product="azure-container-instances">Azure Container Instances</span> | Task model, capacity options and integration with load balancers differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s wave 3 moved 12 components to its managed Kubernetes platform and 9 small web services to serverless containers. The serverless containers cost about a third of what equivalent cluster capacity would have cost at their load.

> [!WARNING]
>
> ### Common Pitfall
>
> Kubernetes for everything. A team with four small services builds its own cluster. It spends more time on cluster upgrades than on its services. Use serverless containers or a shared platform for small workloads.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a new containerized service should run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Serverless containers | Variable load, request-driven, short requests | Least operations; limits on duration and features |
> | Managed container service | Steady services without Kubernetes needs | Simple operations; fewer extensions |
> | Shared managed Kubernetes platform | Services that need Kubernetes features or join a platform | Portable and flexible; depends on a platform team |

<a id="sec-serverless-functions"></a>

## 5.3 Serverless Functions

Functions run small pieces of code in response to events, with no servers to manage. This section describes where they fit and their limits. <a href="#fig-5-3">Figure 5.3</a> shows events triggering functions that the provider scales and bills per use.



<a id="fig-5-3"></a>

![Serverless functions: events trigger code; the provider scales and bills per use](../../assets/diagrams/rendered/ch05-functions.png)

*Figure 5.3: Serverless functions: events trigger code; the provider scales and bills per use*



<a id="sec_5_3_1"></a>

### 5.3.1 Functions as a Service

**Definition.** Functions as a service run short, stateless code in response to events, scaling automatically and billing for executions and duration.

**Purpose.** They fit event-driven tasks without paying for idle capacity.

**What it includes.** Triggers: HTTP requests, messages, file uploads, database changes and schedules. Runtimes for common languages. Automatic scaling, including to zero. Billing per invocation and compute time. Limits on duration, memory and package size.

**Why it is needed.** Functions remove nearly all operational work for small tasks. Their limits and pricing make them a poor fit for long, heavy or steady work.

<a id="sec_5_3_2"></a>

### 5.3.2 Event-Driven Use Cases

**Definition.** Event-driven use cases are tasks that start when something happens and finish quickly.

**Purpose.** They show where functions give the most value.

**What it includes.** Reacting to file uploads, such as resizing images. Sending notifications after an order. Transforming messages between systems. Scheduled clean-up tasks. Light APIs with irregular traffic.

**Why it is needed.** Functions shine when work is triggered irregularly and finishes in seconds. They become complex when many functions call each other in long chains.

<a id="sec_5_3_3"></a>

### 5.3.3 Cold Starts and Latency

**Definition.** Cold starts are the delays when a function runs on a new instance that must load its runtime and code.

**Purpose.** They affect latency for user-facing functions.

**What it includes.** Delays from tens of milliseconds to seconds, depending on runtime and package size. Fewer cold starts at steady traffic. Options to keep instances warm at a cost. Smaller packages and faster runtimes. Latency budgets that allow for them (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>).

**Why it is needed.** Cold starts matter for user requests and little for background tasks. Measure them against the latency budget before choosing functions for user paths.

<a id="sec_5_3_4"></a>

### 5.3.4 State and Duration Limits

**Definition.** State and duration limits are the constraints that functions place on how long code runs and where it keeps data.

**Purpose.** They shape how work is split and where state lives.

**What it includes.** Maximum execution times, often minutes. No local state between invocations. State kept in managed stores, queues or workflow services. Concurrency limits per account. Connection limits on databases, which many function instances can exhaust.

**Why it is needed.** Many function instances can open more database connections than the database allows. Use connection pools, proxies or managed data services designed for this pattern.

<a id="sec_5_3_5"></a>

### 5.3.5 Cost Shape of Functions

**Definition.** The cost shape of functions is how their cost changes with load compared with always-on capacity.

**Purpose.** It shows when functions save money and when they waste it.

**What it includes.** Near-zero cost at low load. Cost proportional to invocations and duration. A crossover point above which reserved capacity costs less. Hidden costs from API gateways, logs and data transfer. <a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a> covers unit costs.

**Why it is needed.** Functions are cheap for irregular work and can become expensive for steady high-volume work. Recalculate when load grows.

**Example.** The retailer’s order notifications ran as functions triggered by order events. They handled about 120,000 messages a day at a cost of a few euros a day.

> [!WARNING]
>
> ### Common Pitfall
>
> The function chain. A team builds checkout as 14 functions calling each other. Latency adds up, failures leave orders half processed, and tracing is hard. Use functions for independent tasks, and workflows or services for long processes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a task should run as a function.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Function | Event-driven, short and irregular work | Little operations; limits and cold starts |
> | Serverless container | Request-driven work with longer duration or custom runtimes | More flexibility; still scales to zero |
> | Long-running service | Steady load or long processing | Predictable cost at volume; always-on capacity |

<a id="sec-microvms-and-webassembly"></a>

## 5.4 MicroVMs and WebAssembly

Some workloads need stronger isolation than containers or faster starts than virtual machines. This section describes microVMs and WebAssembly runtimes. <a href="#fig-5-4">Figure 5.4</a> places microVMs and WebAssembly between containers and virtual machines.



<a id="fig-5-4"></a>

![Isolation and start time: microVMs and WebAssembly between containers and virtual machines](../../assets/diagrams/rendered/ch05-isolation.png)

*Figure 5.4: Isolation and start time: microVMs and WebAssembly between containers and virtual machines*



<a id="sec_5_4_1"></a>

### 5.4.1 MicroVMs

**Definition.** A <span data-term="microvm">microVM</span> is a lightweight virtual machine with a minimal device model that starts in a fraction of a second.

**Purpose.** It gives each workload its own kernel with near-container start times.

**What it includes.** Minimal hypervisors designed for many small machines. Start times of well under a second. A separate kernel per workload. Use by providers for serverless functions and containers. Use by enterprises for running untrusted code, such as agent-generated code (<a href="ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a>).

**Why it is needed.** MicroVMs give strong isolation where containers are not enough. They need more platform work than containers unless a managed service provides them.

<a id="sec_5_4_2"></a>

### 5.4.2 Sandboxed Container Runtimes

**Definition.** Sandboxed container runtimes run containers with an extra isolation layer, such as a user-space kernel or a lightweight virtual machine per container.

**Purpose.** They harden containers without changing how teams build them.

**What it includes.** Runtimes that run each pod in its own lightweight virtual machine. Runtimes that intercept system calls in user space. Compatibility with standard container images. Some performance cost and feature limits.

**Why it is needed.** Sandboxed runtimes are a practical way to run untrusted workloads on Kubernetes. Use them for specific workloads rather than all, because of their overhead.

<a id="sec_5_4_3"></a>

### 5.4.3 WebAssembly Runtimes

**Definition.** WebAssembly runtimes execute portable compiled modules in a sandbox, outside the browser, with very fast start times.

**Purpose.** They run small, portable functions with strong isolation and little overhead.

**What it includes.** Modules compiled from several languages. Start times of milliseconds or less. Capability-based access to files, network and other resources. Use at the edge, in plugins and in function platforms. A component model and system interface still maturing.

**Why it is needed.** WebAssembly suits small functions, plugins and edge code. Its ecosystem is younger than that of containers, so check library and tool support.

<a id="sec_5_4_4"></a>

### 5.4.4 Use Cases for Strong Isolation

**Definition.** Use cases for strong isolation are workloads whose risk justifies isolation beyond standard containers.

**Purpose.** They show when microVMs or sandboxes are worth their cost.

**What it includes.** Code generated or chosen by AI agents. Customer-supplied code or plugins. Multi-tenant platforms where tenants must not reach each other. Processing of untrusted files. Security research and testing.

**Why it is needed.** The question is what happens if the code is malicious. When the answer is “it could reach other workloads or data”, standard containers are not enough.

<a id="sec_5_4_5"></a>

### 5.4.5 Market Examples of Isolation Runtimes

**Definition.** Market examples of isolation runtimes are current open-source projects that provide microVMs, sandboxed containers or WebAssembly execution.

**Purpose.** They help architects find options to evaluate.

**What it includes.** Criteria: isolation model, start time, compatibility with containers and Kubernetes, and maturity. Examples follow.

**Why it is needed.** Managed services often use these projects underneath. Self-running them needs platform skills.

<a id="tbl-5-2"></a>



Table 5.2: Market examples of microVM, sandbox and WebAssembly runtimes (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| MicroVM monitors | <span data-product="cloud-hypervisor">Cloud Hypervisor</span>, <span data-product="firecracker">Firecracker</span> | Device model, start time and supported hosts differ |
| Sandboxed container runtimes | <span data-product="gvisor">gVisor</span>, <span data-product="kata-containers">Kata Containers</span> | User-space kernel or virtual machine per pod; overhead and compatibility differ |
| WebAssembly runtimes and frameworks | <span data-product="spin">Spin</span>, <span data-product="wasmedge">WasmEdge</span>, <span data-product="wasmtime">Wasmtime</span> | Language support, component model support and target environments differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** In year 2 the retailer’s AI platform used a sandboxed container runtime for an agent that ran generated analysis code (<a href="ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a>). Other workloads on the same cluster used the standard runtime.

> [!WARNING]
>
> ### Common Pitfall
>
> Containers for untrusted code. A team runs code written by an AI agent in a normal container on a shared cluster. A crafted package reaches the node’s metadata service and its credentials. Use sandboxed runtimes or microVMs for untrusted code.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to isolate code that the enterprise did not write or review.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Sandboxed container runtime | Kubernetes platform exists; moderate risk | Familiar tooling; some overhead |
> | MicroVM per task | High risk or strong tenant separation | Strong isolation; more platform work |
> | Managed sandbox service | Provider offers one that fits | Little operations; provider dependence and limits |

<a id="sec-compute-decision-method"></a>

## 5.5 A Compute Decision Method

A short method helps teams choose compute consistently. This section describes the questions and the rules that keep platforms few. <a href="#fig-5-5">Figure 5.5</a> asks the compute questions in order, with a default at each answer.



<a id="fig-5-5"></a>

![Compute decision method: questions in order, defaults at each answer](../../assets/diagrams/rendered/ch05-method.png)

*Figure 5.5: Compute decision method: questions in order, defaults at each answer*



<a id="sec_5_5_1"></a>

### 5.5.1 The Decision Questions

**Definition.** The decision questions are a fixed sequence that leads from a workload’s needs to a compute option.

**Purpose.** It makes choices quick and consistent.

**What it includes.** Does the workload need a full operating system, server licences or special hardware? Does it run untrusted code? Is it event-driven and short? Does it need Kubernetes features, such as operators or custom scheduling? Otherwise, use serverless or managed containers.

**Why it is needed.** Most workloads answer “no” to the first three questions. The method then directs them to containers, the enterprise’s default.

<a id="sec_5_5_2"></a>

### 5.5.2 Platform Count

**Definition.** Platform count is the number of compute platforms the enterprise supports.

**Purpose.** It limits the skills, tools and security work spread across platforms.

**What it includes.** A short list, such as virtual machines, one managed Kubernetes platform, serverless containers and functions. Edge Kubernetes for stores (<a href="ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">Chapter 9</a>). Exceptions approved by the design authority. Retirement of platforms that serve few workloads.

**Why it is needed.** Each platform needs patching, monitoring, security controls and on-call skills. Five platforms run well; fifteen run badly.

<a id="sec_5_5_3"></a>

### 5.5.3 Hardware and Accelerators

**Definition.** Hardware and accelerators are compute needs for GPUs, other accelerators, large memory or fast local disks.

**Purpose.** They add a dimension that general methods may miss.

**What it includes.** Accelerator families and their availability by region. Quotas for scarce hardware. Instance types with local disks. Memory-optimized machines for in-memory databases. <a href="ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a> covers AI infrastructure.

**Why it is needed.** Specialized hardware is often scarce. Check availability and quotas before the design depends on it.

<a id="sec_5_5_4"></a>

### 5.5.4 Cost Comparison across Options

**Definition.** Cost comparison across options estimates the full cost of running a workload on each candidate compute option.

**Purpose.** It brings cost into the decision alongside fit.

**What it includes.** Compute charges at expected load and peaks. Idle time. Commitment discounts. Operational work. Supporting services, such as gateways and logging. A recalculation trigger when load changes significantly.

**Why it is needed.** The cheapest option at launch may not be cheapest at scale. Record the load at which another option would win.

<a id="sec_5_5_5"></a>

### 5.5.5 Recording the Choice

**Definition.** Recording the choice means documenting each workload’s compute option and the answers that led to it.

**Purpose.** It lets later teams revisit the choice when conditions change.

**What it includes.** The answers to the decision questions. The option chosen. Exceptions and their reasons. The load or cost at which the choice should be reviewed. A link from the component list.

**Why it is needed.** Without a record, workloads stay on their first runtime long after their needs change. With one, a review can find candidates to move.

**Example.** The retailer’s design authority adopted the method in year 1. Its approved platforms were virtual machines, one managed Kubernetes platform per region, serverless containers, functions and the store edge platform.

> [!WARNING]
>
> ### Common Pitfall
>
> Every team its own platform. Three teams each choose a different container service. Security controls, cost reports and on-call rotas are built three times. Keep a short list of platforms.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the default compute option for new services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Containers on the shared Kubernetes platform | A strong platform team exists | Consistent and portable; platform dependence |
> | Serverless containers | Many small services with variable load | Least operations; provider limits |
> | Choose per service with the method | Diverse workloads | Best fit per service; more variety to support |

*Developed as a case:* [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/shared-clusters/index.html).

<a id="sec-compute-for-six-workloads"></a>

## 5.6 Worked Example — Choosing Compute for Six Workloads

**Context and constraints.** In wave 3 the retailer moved 46 applications, including customer-facing services and the data platform. The *Enterprise Cloud Strategy Handbook*, <a href="ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">Chapter 9</a> (Migration and Modernization Portfolio), plans the waves. The architects applied the compute decision method to six representative workloads to calibrate it before the wave.

**Approach.** Each workload owner answered the four questions. Architects estimated costs at expected load and recorded the review trigger.

<a id="tbl-5-3"></a>



Table 5.3: The retailer’s compute choice for six workloads

| Workload | Key needs | Choice | Review trigger |
|:---|:---|:---|:---|
| Product catalogue API | Variable load, short requests | Serverless containers | Above 40 requests per second sustained |
| Order services | Steady load, Kubernetes operators for messaging | Managed Kubernetes platform | Platform change |
| Image intake (checks, master copy) | Triggered by uploads, seconds per file | Functions | Above 2 million images a month |
| Merchandising database | Core-based licence | Dedicated hosts with own licences | Licence renewal |
| Nightly analytics jobs | Interruptible, heavy | Spot virtual machines with checkpoints | Spot interruptions above 10 % |
| Supplier portal plugin runner | Supplier-provided scripts | Sandboxed runtime class on the Kubernetes platform | Any change of supplier access |



**Decisions.** The six choices used four of the five approved platforms, plus the sandboxed runtime class of Kubernetes. The supplier portal plugin runner received the sandboxed runtime because suppliers uploaded their own scripts. <a href="#fig-5-6">Figure 5.6</a> takes six workloads through the method and shows the spot choice that failed in December.



<a id="fig-5-6"></a>

![Six workloads through the decision method. Dashed arrows: the spot choice that failed in December and its fix](../../assets/diagrams/rendered/ch05-six.png)

*Figure 5.6: Six workloads through the decision method. Dashed arrows: the spot choice that failed in December and its fix*



**Failure scenario.** In December spot capacity in the region became scarce. The nightly analytics jobs were interrupted repeatedly, and replenishment reports arrived three hours late on two mornings. The jobs gained an on-demand fallback that started when a job risked missing its 6:00 deadline.

**Outcome.** The method took about 30 minutes per workload once teams knew it. Of the 46 wave 3 applications, all but two followed its default answer; the two exceptions were approved with review dates.

> [!NOTE]
>
> ### Review Checklist — Choosing Compute
>
> - □ Each workload’s compute option follows the decision questions and is recorded.
> - □ Virtual machines run from images in scaling groups and are replaced, not repaired.
> - □ Bare metal and dedicated hosts have licence or hardware reasons.
> - □ Small and variable services use serverless containers rather than dedicated clusters.
> - □ Functions handle short, event-driven tasks and avoid long chains.
> - □ Untrusted code runs in sandboxed runtimes or microVMs.
> - □ The number of compute platforms is small and reviewed.
> - □ Spot capacity has a fallback for work with deadlines.

*Developed as a case:* [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/shared-clusters/index.html).

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- Virtual machines offer control; managed containers offer portable packaging with little operations; functions offer event-driven scaling.
- Serverless containers suit many small services better than dedicated clusters.
- MicroVMs, sandboxed runtimes and WebAssembly provide strong isolation for untrusted code and fast starts.
- A short decision method with a small set of platforms keeps choices consistent and operations manageable.
- Record each choice and the load or cost that should trigger a review.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  Which of your workloads run on a platform chosen by habit rather than need?
2.  How many compute platforms do you run, and which serve only a handful of workloads?
3.  Where does untrusted code run in your estate today?
4.  Which of your spot-based jobs have a deadline and no fallback?
5.  When did you last rightsize your migrated virtual machines?

<a id="sec_5_8"></a>

## 5.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): compute choices in solution design.
- *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security): security of compute platforms.
- *Solutions Architecture Handbook*, [Chapter 17](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_ch_17) (Platform Architecture): platforms that offer compute to teams.

---

← [4. Reference Architectures and Well-Architected Reviews](ch04-reference-architectures-and-well-architected-reviews.md) · [Contents](../../README.md) · [6. Kubernetes Platform Architecture](ch06-kubernetes-platform-architecture.md) →
