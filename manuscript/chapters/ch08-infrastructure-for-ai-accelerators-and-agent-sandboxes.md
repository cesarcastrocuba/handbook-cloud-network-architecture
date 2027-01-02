← [7. Storage and Stateful Workloads](ch07-storage-and-stateful-workloads.md) · [Contents](../../README.md) · [9. Hybrid and Edge Solutions](ch09-hybrid-and-edge-solutions.md) →

<a id="sec-ai-infrastructure"></a>

# 8. Infrastructure for AI: Accelerators and Agent Sandboxes

AI workloads bring new demands to infrastructure: scarce accelerators, model servers that scale differently from web services, and agents that run code and call tools on the enterprise’s behalf. This chapter describes accelerators and their instance families, the placement and scaling of model serving, and agent runtimes in the cloud. It covers sandboxes that isolate agents, and the cost and capacity of AI infrastructure. It closes with an isolated runtime for the retailer’s store operations agent. Model choice and AI system design belong to the *AI Systems Architecture Handbook*; this chapter covers where and how AI workloads run.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A team needs accelerators and finds them scarce or expensive.
> - A model served by the enterprise must scale with traffic that changes by the hour.
> - Agents will run generated code or call tools that change systems.
> - The enterprise must decide between managed agent runtimes and its own platform.
> - AI infrastructure costs rise faster than the value they deliver.

> [!TIP]
>
> ### Key Takeaway
>
> Accelerators are scarce, so AI designs start with capacity: quotas, reservations and fallbacks. Model serving is placed by latency, data and cost, and often bought as a managed service rather than built. Agents need runtimes with strong isolation, scoped identities and controlled network access, because they act on generated instructions. Cost and capacity are managed per use case, with smaller models and shared platforms where they suffice.

<a id="sec-accelerators"></a>

## 8.1 Accelerators and Instance Families

Accelerators run the matrix arithmetic of AI far faster than general processors. This section describes their kinds and how to obtain them in the cloud. <a href="#fig-8-1">Figure 8.1</a> shows the kinds of accelerator, instance families and ways to obtain capacity.



<a id="fig-8-1"></a>

![Accelerators in the cloud: kinds, instance families and ways to obtain capacity](../../assets/diagrams/rendered/ch08-accel.png)

*Figure 8.1: Accelerators in the cloud: kinds, instance families and ways to obtain capacity*



<a id="sec_8_1_1"></a>

### 8.1.1 Kinds of Accelerators

**Definition.** An accelerator is a processor designed for the parallel arithmetic of AI training and inference, such as a GPU or a provider-designed AI chip.

**Purpose.** It makes AI workloads feasible in time and cost.

**What it includes.** GPUs from chip vendors, the most widely supported. Provider-designed chips for training and inference, available only in that provider’s cloud. Memory per accelerator, which limits model size. Interconnects between accelerators for large training jobs. Software stacks and drivers that applications depend on.

**Why it is needed.** Software support often decides more than raw speed. Most model servers and frameworks support GPUs first; provider chips can cost less but need tested software support.

<a id="sec_8_1_2"></a>

### 8.1.2 Accelerator Instance Families

**Definition.** Accelerator instance families are the virtual machine types that include one or more accelerators with matched CPU, memory and network.

**Purpose.** They package accelerators in the sizes that workloads use.

**What it includes.** Families for training, with many accelerators and fast interconnects. Families for inference, with fewer or smaller accelerators. Fractional or shared accelerators for small models. Regional availability, which varies widely. Managed services that hide instance choice.

**Why it is needed.** Inference rarely needs the largest training instances. Matching the family to model size and traffic cuts cost more than any discount.

<a id="sec_8_1_3"></a>

### 8.1.3 Obtaining Capacity

**Definition.** Obtaining capacity is the set of ways to secure accelerators when they are needed.

**Purpose.** It turns scarce hardware into predictable supply.

**What it includes.** On-demand capacity, subject to quotas and availability. Reservations and capacity blocks for fixed periods, such as weeks before a peak. Commitments over one to three years. Spot capacity at a discount, with interruptions. Specialized GPU clouds as an additional source.

**Why it is needed.** Accelerator quotas are often refused or delayed. Plans that rely on on-demand capacity at peak need a reservation or a fallback route.

<a id="sec_8_1_4"></a>

### 8.1.4 Accelerators at the Edge

**Definition.** Accelerators at the edge are small inference chips or GPUs in store, plant or device hardware.

**Purpose.** They run models where data is created and networks are limited.

**What it includes.** Inference modules in edge nodes and cameras. Small models suited to their memory. Model updates through the edge fleet (<a href="ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">Chapter 9</a>). Power and heat limits in sites.

**Why it is needed.** Edge accelerators suit small, frequent tasks, such as counting people in a queue. Large models stay central.

<a id="sec_8_1_5"></a>

### 8.1.5 Choosing Hardware for a Workload

**Definition.** Choosing hardware for a workload matches the accelerator, instance family and capacity model to the workload’s model size, latency and schedule.

**Purpose.** It avoids both shortages and waste.

**What it includes.** Model size and memory needs. Latency and throughput targets. Training, fine-tuning or inference. Schedule: steady, seasonal or occasional. Software support. Data location and residency.

**Why it is needed.** Many workloads need no dedicated accelerators at all, because a managed model service runs the model. Start by asking whether the enterprise must run the model itself.

<a id="tbl-8-1"></a>



Table 8.1: Market examples of AI accelerators (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| GPUs and AI accelerators from chip vendors | <span data-product="amd-instinct">AMD Instinct</span>, <span data-product="nvidia-data-center-gpus">NVIDIA data centre GPUs</span> | Memory, interconnect and software ecosystem differ |
| Provider-designed AI chips | <span data-product="aws-trainium">AWS Trainium</span>, <span data-product="google-cloud-tpu">Google Cloud TPU</span> | Available only in one provider’s cloud; software support differs |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer bought no accelerators (the *Enterprise Cloud Strategy Handbook*, Chapter 22 (AI and Accelerated Infrastructure Strategy)). Its demand forecasting retrained weekly on 8 accelerators for about 6 hours, on spot capacity with checkpoints.

> [!WARNING]
>
> ### Common Pitfall
>
> Training-class hardware for inference. A team serves a mid-size model on the largest accelerator instance. Utilization stays under 15 %, and the bill exceeds the use case’s value. Size inference hardware to the model and traffic.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to secure accelerator capacity for a seasonal peak.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Reservation or capacity block for the peak weeks | Known peak dates | Capacity assured; paid whether used or not |
> | On-demand with a fallback route to another region or model | Moderate peaks; flexible routing | Lower cost; risk of degraded service |
> | Commitment over one to three years | Steady, long-term need | Lowest unit cost; long lock-in |

<a id="sec-serving-models"></a>

## 8.2 Serving Models: Placement and Scaling

Serving runs a model so that applications can call it. This section describes whether to buy or build serving, where to place it and how it scales. <a href="#fig-8-2">Figure 8.2</a> compares managed model services with self-served models behind a gateway.



<a id="fig-8-2"></a>

![Serving models: managed model services or self-served models behind a gateway](../../assets/diagrams/rendered/ch08-serving.png)

*Figure 8.2: Serving models: managed model services or self-served models behind a gateway*



<a id="sec_8_2_1"></a>

### 8.2.1 Managed Model Services

**Definition.** Managed model services offer models through APIs, with the provider running the serving infrastructure.

**Purpose.** They remove serving work and give access to models that the enterprise could not host.

**What it includes.** Catalogues of models from several developers. Pay per token or provisioned throughput. Regional endpoints and data handling terms. Private endpoints from virtual networks (<a href="ch11-connectivity-patterns.md#sec-connectivity-patterns">Chapter 11</a>). Quotas per model and region.

**Why it is needed.** For most use cases, managed services are the cheapest and fastest way to use models. Data handling terms and regional availability decide which ones the enterprise may use.

<a id="sec_8_2_2"></a>

### 8.2.2 Self-Served Models

**Definition.** Self-served models run on model servers that the enterprise deploys on its own accelerators.

**Purpose.** They serve open-weight or fine-tuned models that must run under the enterprise’s control.

**What it includes.** Model servers that batch requests and manage accelerator memory. Deployment on a Kubernetes cluster with accelerator node pools or on dedicated instances. Model files from a registry. Scaling on queue length or tokens per second. The *Infrastructure Engineering Handbook* covers operation.

**Why it is needed.** Self-serving gives control and can cut cost at steady high volume. It needs accelerators, skills and patching, which many use cases do not justify.

<a id="sec_8_2_3"></a>

### 8.2.3 The Model Gateway in the Infrastructure

**Definition.** The model gateway is the shared service through which applications and agents reach models, enforcing access, routing, limits and logging.

**Purpose.** It gives one control point for model use across providers and deployments.

**What it includes.** Authentication of callers and per-use-case limits. Routing to managed or self-served models. Fallback routes when a model or region is unavailable. Usage and cost records. Placement in the AI platform account with private connectivity. The *Enterprise AI Governance Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy) (Shared AI Platform Strategy), covers the gateway as a platform.

**Why it is needed.** The gateway is a single path for every AI call, so it must be highly available. Run it in two regions and include it in the resilience view.

<a id="sec_8_2_4"></a>

### 8.2.4 Placing Model Serving

**Definition.** Placing model serving is choosing the region, account and network position of model endpoints.

**Purpose.** It balances latency, data residency and cost.

**What it includes.** Regions allowed for the data in prompts and outputs. Latency for interactive uses. Capacity available per region. Private endpoints rather than public ones. A second region for fallback.

**Why it is needed.** Model availability differs by region. A design that needs a model in two EU regions must check both before committing.

<a id="sec_8_2_5"></a>

### 8.2.5 Scaling Model Serving

**Definition.** Scaling model serving adjusts capacity to the rate of requests and tokens.

**Purpose.** It keeps latency acceptable without paying for idle accelerators.

**What it includes.** Metrics: queue length, tokens per second, time to first token. Scale-up time, which is slow when models must load onto new accelerators. Minimum warm capacity. Provisioned throughput for steady base load plus on-demand for peaks. Quotas that cap scaling.

**Why it is needed.** Model servers scale more slowly than web services, because loading a model takes minutes. Keep warm capacity for interactive uses.

<a id="tbl-8-2"></a>



Table 8.2: Market examples of model servers and managed model catalogues (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Open-source model servers | <span data-product="kserve">KServe</span>, <span data-product="sglang">SGLang</span>, <span data-product="vllm">vLLM</span> | Batching, supported hardware and Kubernetes integration differ |
| Managed model catalogues | <span data-product="amazon-bedrock">Amazon Bedrock</span>, <span data-product="gemini-enterprise-agent-platform">Gemini Enterprise Agent Platform</span>, <span data-product="microsoft-foundry-models">Microsoft Foundry Models</span> | Models offered, regions, data terms and throughput options differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s contact centre assistant used a model from its primary provider’s catalogue. Provisioned throughput covered about 70 % of expected load, and on-demand capacity covered peaks, all behind the model gateway with a private endpoint.

> [!WARNING]
>
> ### Common Pitfall
>
> One region for every AI call. The gateway and its model endpoint run in one region. In a December peak the regional quota is reached and the assistant stops for two hours. Give the gateway a fallback route to a second region.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether to self-serve a model.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed model service | A suitable model is offered with acceptable terms | Least work; per-token cost and provider dependence |
> | Self-served open-weight model | Control, residency or steady high volume justify it | Control and possible savings; accelerators and skills needed |
> | Both behind a gateway | Mixed needs across use cases | Flexibility; two serving models to run |

<a id="sec-agent-runtimes"></a>

## 8.3 Agent Runtimes in the Cloud

Agents plan, call tools and sometimes write code. Their runtime is where they execute and keep session state. This section describes the options. <a href="#fig-8-3">Figure 8.3</a> shows the sessions, tools, identity and state of an agent runtime.



<a id="fig-8-3"></a>

![An agent runtime: sessions, tools, identity and state, in a managed service or on the platform](../../assets/diagrams/rendered/ch08-runtime.png)

*Figure 8.3: An agent runtime: sessions, tools, identity and state, in a managed service or on the platform*



<a id="sec_8_3_1"></a>

### 8.3.1 What an Agent Runtime Does

**Definition.** An agent runtime is the environment that hosts an agent’s sessions, runs its loop of model calls and tool calls, and keeps its state.

**Purpose.** It gives agents a place to run with the controls that their actions need.

**What it includes.** Session management and isolation between sessions. State and memory storage. Tool calling through gateways. Identity for the agent and for each session. Limits on time, tokens and actions. Logs and traces of every step. The *AI Systems Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns) (Agent Architecture Patterns), covers agent design.

**Why it is needed.** Agents differ from services because their next action comes from a model, not from code the team wrote. The runtime must assume that any action may be wrong or manipulated.

<a id="sec_8_3_2"></a>

### 8.3.2 Managed Agent Runtimes

**Definition.** Managed agent runtimes are provider services that host agents, with sessions, scaling, identity integration and isolation built in.

**Purpose.** They give production-grade agent hosting without building a platform.

**What it includes.** Per-session isolation, often in microVMs. Scaling to many concurrent sessions. Integration with the provider’s identity, gateways and observability. Session limits and pricing per use. Regional availability.

**Why it is needed.** Managed runtimes suit enterprises that run agents on one provider. They tie agents to that provider’s tools and limits.

<a id="sec_8_3_3"></a>

### 8.3.3 Agents on the Enterprise Platform

**Definition.** Agents on the enterprise platform run as workloads on the enterprise’s own Kubernetes or container services.

**Purpose.** They keep agents under the same controls and tools as other workloads.

**What it includes.** Agent services in the AI platform’s cluster. Sandboxed runtimes or microVMs for sessions that run code (<a href="ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a>). Workload identities per agent. Network policies and egress controls. The same deployment and policy pipelines as other services.

**Why it is needed.** Running agents on the platform gives control and portability. It also leaves session isolation and scaling to the platform team.

<a id="sec_8_3_4"></a>

### 8.3.4 Network Controls for Agents

**Definition.** Network controls for agents restrict which destinations an agent and its sandboxes can reach.

**Purpose.** They limit what a manipulated agent can exfiltrate or attack.

**What it includes.** Egress allow-lists of approved APIs and model endpoints. No direct internet access from sandboxes by default. Private endpoints to tools and models. DNS filtering. Logs of every outbound connection.

**Why it is needed.** An agent with open internet access can send data anywhere a prompt tells it. Egress control is the infrastructure’s main defence against prompt injection.

<a id="sec_8_3_5"></a>

### 8.3.5 Session State and Memory

**Definition.** Session state and memory are the data an agent keeps within and across sessions.

**Purpose.** They make agents useful over time while creating new data to protect.

**What it includes.** Short-term state for one session. Long-term memory across sessions. Storage in managed stores with encryption. Retention rules. Separation of memory per user or tenant. The *AI Systems Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch12-memory-and-state-architecture.md#sec-memory-state) (Memory and State Architecture), covers design.

**Why it is needed.** Agent memory is data like any other and falls under residency and retention rules. Separate it per user to prevent one user’s data from appearing in another’s session.

**Example.** The retailer’s AI platform hosted agents on its dedicated cluster from year 2. It ran a read-only diagnostic agent for operations and, in year 3, the store operations agent (see the worked example).

> [!WARNING]
>
> ### Common Pitfall
>
> The open egress. An agent that summarizes supplier emails runs with default internet access. A crafted email instructs it to send order data to an outside address, and it does. Allow only listed destinations.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where the enterprise’s agents run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed agent runtime of the primary provider | Agents mostly use that provider’s models and tools | Quick, scalable and isolated; provider ties |
> | The enterprise’s AI platform | Control and portability matter; platform team exists | Same controls as other workloads; more platform work |
> | Both, by risk and need | Varied agents | Fit per agent; two runtimes to govern |

<a id="sec-agent-sandboxes"></a>

## 8.4 Sandboxes for Agents: Containers, MicroVMs and Managed Services

Agents that run code need sandboxes. This section describes the levels of isolation and how to choose among them. <a href="#fig-8-4">Figure 8.4</a> orders the sandbox levels for generated code from weakest to strongest.



<a id="fig-8-4"></a>

![Sandbox levels for agent-generated code, from weakest to strongest isolation](../../assets/diagrams/rendered/ch08-sandbox.png)

*Figure 8.4: Sandbox levels for agent-generated code, from weakest to strongest isolation*



<a id="sec_8_4_1"></a>

### 8.4.1 Why Agents Need Sandboxes

**Definition.** An <span data-term="agent-sandbox">agent sandbox</span> is an isolated environment where an agent runs code or commands without access to systems outside the allowed scope.

**Purpose.** It contains the damage from wrong or malicious code generated by a model.

**What it includes.** Generated analysis scripts. Commands in development or operations agents. Files processed from untrusted sources. Packages downloaded at run time. Each of these can be harmful if a prompt is manipulated.

**Why it is needed.** Code from a model is untrusted code. The sandbox exists because the enterprise cannot review it before it runs.

<a id="sec_8_4_2"></a>

### 8.4.2 Levels of Isolation

**Definition.** Levels of isolation are the strengths of separation that sandboxes provide.

**Purpose.** They let architects match isolation to risk.

**What it includes.** Standard containers: shared kernel, weakest. Sandboxed container runtimes: a user-space kernel or a lightweight virtual machine per pod. MicroVMs per session: a separate kernel, strong isolation. Separate accounts and networks: isolation of identity and network as well as compute.

**Why it is needed.** The level depends on what the code could reach. Code that only reads public data needs less isolation than code next to customer data.

<a id="sec_8_4_3"></a>

### 8.4.3 Resource and Time Limits

**Definition.** Resource and time limits cap the CPU, memory, disk, network and duration a sandbox may use.

**Purpose.** They stop runaway or abusive code from consuming capacity or running indefinitely.

**What it includes.** CPU and memory limits. Disk quotas. Bandwidth limits. Maximum session duration. Automatic destruction at the end of a session. Limits on the number of concurrent sandboxes per agent.

**Why it is needed.** Without limits, a loop in generated code can consume a node. Short-lived sandboxes destroyed after each session also remove anything an attacker left behind.

<a id="sec_8_4_4"></a>

### 8.4.4 Credentials in Sandboxes

**Definition.** Credentials in sandboxes are the identities and tokens that code inside a sandbox can use.

**Purpose.** They decide what a compromised sandbox can do beyond its walls.

**What it includes.** No long-lived keys inside sandboxes. Short-lived tokens scoped to one session and task. No access to cloud metadata services. Tokens exchanged for the user’s or store’s scope rather than a broad service identity. <a href="ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a> covers permissions of agents.

**Why it is needed.** A strongly isolated sandbox with a powerful token is not isolated. Scope credentials as carefully as compute.

<a id="sec_8_4_5"></a>

### 8.4.5 Managed Sandbox Services

**Definition.** Managed sandbox services provide isolated environments for running code on demand, often built on microVMs, through an API.

**Purpose.** They give strong isolation without running a sandbox platform.

**What it includes.** Sandboxes created per session in seconds. Isolation in microVMs or similar. File systems and tools inside the sandbox. Limits and pricing per use. Data location and terms of the service.

**Why it is needed.** Managed sandboxes are quick to adopt. Data sent to them leaves the enterprise’s accounts unless the service runs inside them, which matters for residency.

<a id="tbl-8-3"></a>



Table 8.3: Market examples of agent runtimes and sandbox platforms (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Managed agent runtimes of cloud providers | <span data-product="amazon-bedrock-agentcore">Amazon Bedrock AgentCore Runtime</span>, <span data-product="azure-container-apps-dynamic-sessions">Azure Container Apps dynamic sessions</span>, <span data-product="microsoft-foundry-agent-service">Microsoft Foundry Agent Service</span> | Session isolation, limits and integration with each provider’s tools differ |
| Sandbox platforms | <span data-product="daytona">Daytona</span>, <span data-product="docker-sandboxes">Docker Sandboxes</span>, <span data-product="e2b">E2B</span>, <span data-product="modal-sandboxes">Modal Sandboxes</span> | Hosting model, isolation technology and where data is processed differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s analysis agent ran each session in a sandboxed container runtime on the AI cluster. Sessions had no internet access and a token that could only read one data product.

> [!WARNING]
>
> ### Common Pitfall
>
> A sandbox with the keys inside. A team runs agent code in a microVM but mounts a service account key with write access to all stores. The isolation stops nothing. Give sandboxes short-lived, narrow tokens.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the isolation level for an agent that runs generated code.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Sandboxed container runtime on the platform | Code reads limited internal data | Familiar platform; moderate isolation |
> | MicroVM per session, on the platform or managed | Code is near sensitive data or systems | Strong isolation; more cost per session |
> | Separate account and network | Code handles untrusted inputs or broad tools | Strongest containment; most setup and operations |

<a id="sec-ai-cost-and-capacity"></a>

## 8.5 Cost and Capacity of AI Infrastructure

AI infrastructure is expensive and its demand is hard to forecast. This section describes how to manage its cost and capacity. <a href="#fig-8-5">Figure 8.5</a> shows model size, routing and capacity plans driving the cost of each use case.



<a id="fig-8-5"></a>

![Cost and capacity of AI: per use case, with model size, routing and capacity plans](../../assets/diagrams/rendered/ch08-aicost.png)

*Figure 8.5: Cost and capacity of AI: per use case, with model size, routing and capacity plans*



<a id="sec_8_5_1"></a>

### 8.5.1 Cost per Use Case

**Definition.** Cost per use case is the infrastructure cost of an AI use case divided by its outcomes, such as contacts or forecasts.

**Purpose.** It ties AI spending to value.

**What it includes.** Model charges per token or throughput. Accelerator hours for self-served models and training. Gateway, storage and network costs. Volumes of outcomes. Records from the gateway that attribute usage to use cases.

**Why it is needed.** Total AI spend tells little. Cost per outcome shows which use cases pay for themselves and which need a cheaper design.

<a id="sec_8_5_2"></a>

### 8.5.2 Matching Model Size to the Task

**Definition.** Matching model size to the task means using the smallest model that meets a task’s quality target.

**Purpose.** It cuts cost, latency and energy use.

**What it includes.** Evaluations that compare models on the task. Routing simple tasks to small models and hard ones to large models. Caching repeated answers. Shorter prompts and context. Reviews when new models appear. The *AI Systems Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch18-cost-architecture.md#sec-cost-architecture) (Cost Architecture), covers cost design.

**Why it is needed.** Using the largest model for every task is the most common source of waste. Small models handle classification and summarization well.

<a id="sec_8_5_3"></a>

### 8.5.3 Capacity Planning for AI

**Definition.** Capacity planning for AI forecasts the throughput and accelerators that AI use cases need, with plans for peaks and failures.

**Purpose.** It keeps AI services available when demand rises.

**What it includes.** Base load covered by provisioned throughput or reservations. Peaks covered by on-demand capacity. Fallback routes to another region or model. Quota requests weeks before peaks. Regular capacity reviews with the AI platform team.

**Why it is needed.** AI capacity cannot always be bought on the day. Plans made months ahead for known peaks avoid emergencies.

<a id="sec_8_5_4"></a>

### 8.5.4 Training and Batch Schedules

**Definition.** Training and batch schedules are the timing of large AI jobs, such as retraining and batch inference.

**Purpose.** They use cheaper capacity and avoid competing with interactive use.

**What it includes.** Jobs on spot capacity with checkpoints. Runs at times of lower prices or grid carbon intensity. Deadlines and fallbacks when spot capacity is scarce. Reserved blocks for critical runs before peaks.

**Why it is needed.** Batch AI work is flexible in time. Scheduling it well can cut its cost by half or more.

<a id="sec_8_5_5"></a>

### 8.5.5 Sharing AI Infrastructure

**Definition.** Sharing AI infrastructure means running gateways, model servers, sandboxes and accelerator pools as shared platform services.

**Purpose.** It spreads fixed costs and skills across use cases.

**What it includes.** One gateway for all use cases. Shared accelerator node pools with quotas per team. Shared sandbox services. Chargeback or showback by use case. A platform team that owns capacity.

**Why it is needed.** Each team buying its own accelerators wastes capacity. A shared pool with quotas uses expensive hardware far better.

**Example.** In year 3 the retailer moved the assistant’s summarization to a smaller model and cut its cost per contact by about a third. The AI platform team reviewed capacity quarterly and requested quotas six weeks before December. The rule came from the quota event of year 2 (the *Enterprise Cloud Strategy Handbook*, <a href="ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a> (AI and Accelerated Infrastructure Strategy)).

> [!WARNING]
>
> ### Common Pitfall
>
> The peak without a plan. An assistant runs on on-demand capacity only. In the second week of December the regional quota is reached and requests fail for about two hours. Plan base, peak and fallback capacity.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to cover the base load of an interactive AI service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provisioned throughput or reservation | Steady, predictable base load | Assured capacity; paid when idle |
> | On-demand only | Small or unpredictable load | No commitment; risk at peaks |
> | Self-served on reserved accelerators | High steady volume on an open-weight model | Lowest unit cost at scale; most work |

<a id="sec-store-operations-agent"></a>

## 8.6 Worked Example — An Isolated Runtime for the Store Operations Agent

**Context and constraints.** In year 3 the retailer piloted a store operations agent for store managers. It answered questions on stock and deliveries, proposed replenishment exceptions and opened maintenance tickets. It could run small analysis scripts on store data. Any order above a threshold needed the manager’s approval. The pilot covered 20 stores.

**Approach.** The cloud and network architect designed the runtime with the AI platform team and the security architect. They compared a managed agent runtime with the enterprise’s AI platform.

<a id="tbl-8-4"></a>



Table 8.4: The retailer’s agent runtime design

| Element | Design | Reason |
|:---|:---|:---|
| Runtime | Agent service on the AI platform cluster | Same policies and pipelines as other workloads |
| Scripts | MicroVM per session through a sandboxed runtime class, destroyed after use | Generated code near store data |
| Network | Egress only to the model gateway and four internal APIs | Prompt injection containment |
| Identity | Workload identity for the agent; per-session token for the manager’s store | Least privilege per session |
| Approvals | Orders above the threshold and all tickets confirmed by the manager | Human control of actions with effects |



**Decisions.** The agent ran on the platform rather than a managed runtime, because its tools were internal APIs behind private endpoints. Each session received a token exchanged for the manager’s store only. <a href="#fig-8-6">Figure 8.6</a> shows the agent’s runtime and the shared token found in the pilot.



<a id="fig-8-6"></a>

![The store operations agent’s runtime. Dashed arrows: the shared token found in the pilot and its fix](../../assets/diagrams/rendered/ch08-agent.png)

*Figure 8.6: The store operations agent’s runtime. Dashed arrows: the shared token found in the pilot and its fix*



**Failure scenario.** In the second pilot week, the ticket tool still used a shared service token with access to every store. A manager pasted a supplier message that named other store numbers, and the agent opened maintenance tickets for 14 stores outside the pilot. The manager confirmed them in one batch, and the approval screen did not show the store number. The tool was changed to use the per-session token, and the ticket API rejected requests for other stores.

**Outcome.** After the fix, the pilot ran six more weeks without actions outside a manager’s store. Managers approved about 80 % of proposed replenishment exceptions. The runtime design became the AI platform’s pattern for agents that act on store systems.

> [!NOTE]
>
> ### Review Checklist — Infrastructure for AI: Accelerators and Agent Sandboxes
>
> - □ Accelerator needs have quotas, reservations or fallbacks for peaks.
> - □ Inference hardware is sized to the model and traffic.
> - □ Managed model services are used unless control or volume justify self-serving.
> - □ The model gateway runs in two regions with fallback routes.
> - □ Agents run with scoped workload identities and per-session tokens.
> - □ Agent egress is limited to listed destinations.
> - □ Generated code runs in sandboxes matched to its risk, with limits and destruction after use.
> - □ AI costs are tracked per use case and reviewed with model size in mind.

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- Accelerators are scarce; capacity plans with reservations and fallbacks come before designs that depend on them.
- Managed model services suit most use cases; self-serving suits control and high steady volume.
- Agent runtimes need session isolation, scoped identities, egress control and logs of every step.
- Sandboxes for generated code range from sandboxed containers to microVMs and separate accounts, with narrow credentials inside.
- AI cost is managed per use case, with the smallest model that meets the task.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  Which of your AI services would stop at a regional quota, and what is their fallback?
2.  Where does code generated by your agents run, and what can it reach?
3.  Which agent tools use shared service identities rather than per-session tokens?
4.  Which AI use cases use a larger model than their task needs?
5.  Who in your enterprise owns AI capacity planning?

<a id="sec_8_8"></a>

## 8.8 Further Reading

- *AI Systems Architecture Handbook*, [Chapter 4](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch04-model-selection-and-sourcing.md#sec-model-selection-sourcing) (Model Selection and Sourcing): choosing and sourcing models.
- *AI Systems Architecture Handbook*, [Chapter 17](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch17-performance-latency-and-capacity.md#sec-performance-latency-capacity) (Performance, Latency and Capacity): capacity of AI systems.
- *AI Software Engineering Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-ai-software-engineering/blob/read/manuscript/chapters/ch19-the-developer-platform-for-agents.md#sec-developer-platform-agents) (The Developer Platform for Agents): sandboxes for coding agents.
- *Enterprise AI Governance Handbook*, [Chapter 16](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch16-shared-ai-platform-strategy.md#sec-shared-ai-platform-strategy) (Shared AI Platform Strategy): the shared AI platform and its gateway.

---

← [7. Storage and Stateful Workloads](ch07-storage-and-stateful-workloads.md) · [Contents](../../README.md) · [9. Hybrid and Edge Solutions](ch09-hybrid-and-edge-solutions.md) →
