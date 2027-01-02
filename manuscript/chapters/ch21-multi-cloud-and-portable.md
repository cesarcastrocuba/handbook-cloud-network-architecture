← [20. Migrating Workloads](ch20-migrating-workloads.md) · [Contents](../../README.md) · [22. Documenting Infrastructure Architecture](ch22-documenting-infrastructure.md) →

<a id="sec-portable-solutions"></a>

# 21. Multi-Cloud and Portable Solutions

The enterprise strategy decides whether to use more than one provider and how much portability to buy. The *Enterprise Cloud Strategy Handbook*, <a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a> (Concentration, Exit and Provider Risk), covers that strategy. Solution designs then decide what that means in practice: which layers are portable, which are not and what portability costs. This chapter describes reasons for more than one provider and abstraction layers. It covers Kubernetes as a portability layer, data gravity and portability, and the cost of portability. It closes with running one of the retailer’s analytics workloads in a second cloud.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution must run, or be able to run, on more than one provider.
> - An exit plan requires evidence that a solution can move.
> - Teams propose an abstraction layer to avoid lock-in, and nobody has priced it.
> - A workload in a second provider needs data that lives in the first.
> - Sovereignty or regulation requires certain workloads to run with a specific provider.

> [!TIP]
>
> ### Key Takeaway
>
> Portability is bought per layer and per solution, where the reason justifies the cost. Kubernetes, infrastructure code, open data formats and standard interfaces give most portability for the least effort. Data is the hardest part to move, so designs place work near data and move results, not raw data. Portability that has not been exercised is a claim; a periodic move of one real workload is the evidence.

<a id="sec-reasons-for-multi-cloud"></a>

## 21.1 Reasons for More Than One Provider

Enterprises use several providers for different reasons. This section describes them and what each requires of solutions. <a href="#fig-21-1">Figure 21.1</a> lists the reasons for a second provider and what each asks of solutions.



<a id="fig-21-1"></a>

![Reasons for more than one provider and what each asks of solutions](../../assets/diagrams/rendered/ch21-reasons.png)

*Figure 21.1: Reasons for more than one provider and what each asks of solutions*



<a id="sec_21_1_1"></a>

### 21.1.1 Multi-Cloud

**Definition.** <span data-term="multi-cloud">Multi-cloud</span> is the use of more than one public cloud provider by an enterprise, for different solutions or for parts of one solution.

**Purpose.** It addresses risks and needs that one provider cannot.

**What it includes.** Different solutions on different providers. One solution split across providers. Standby or exit capacity with a second provider. Shared identity, network and operations across providers.

**Why it is needed.** Multi-cloud brings choice and resilience at the price of complexity. Each solution should know why it is multi-cloud, or why it is not.

<a id="sec_21_1_2"></a>

### 21.1.2 Exit and Concentration Risk

**Definition.** Exit and concentration risk is the exposure created by depending heavily on one provider.

**Purpose.** It is the most common reason regulators and boards ask about other providers.

**What it includes.** Exit plans for important services. Evidence that services can move. Contracts with exit assistance. Second providers ready for recovery or exit scenarios. Requirements from regulation on outsourcing and operational resilience.

**Why it is needed.** An <span data-term="exit-plan">exit plan</span> that has never been tested is a document. Solutions in scope need designs that make the plan credible.

<a id="sec_21_1_3"></a>

### 21.1.3 Sovereignty and Regulation

**Definition.** Sovereignty and regulation as reasons place workloads with providers that meet legal or contractual requirements on jurisdiction and control.

**Purpose.** They keep regulated workloads within permitted boundaries.

**What it includes.** Providers operated under a specific jurisdiction. Sovereign offerings of large providers. Data residency and key control requirements. Workloads classified by sensitivity (the *Enterprise Cloud Strategy Handbook*, <a href="ch17-performance-capacity-and-observability.md#sec-performance-capacity">Chapter 17</a> (Sovereignty, Regulation and Data Residency)).

**Why it is needed.** Sovereignty requirements apply to some workloads, not all. Solutions with mixed sensitivity may split across providers.

<a id="sec_21_1_4"></a>

### 21.1.4 Best Service for a Workload

**Definition.** Best service for a workload chooses a provider because it offers a service another does not, such as a specific model or analytics platform.

**Purpose.** It gives solutions access to distinctive capabilities.

**What it includes.** Specific AI models, accelerators or analytics services. Integration with SaaS that runs on one provider. Price or capacity advantages for a workload. Connectivity and identity across providers.

**Why it is needed.** Choosing the best service per workload adds providers one by one. Each addition needs a reason that outweighs its operating cost.

<a id="sec_21_1_5"></a>

### 21.1.5 Multi-Cloud by History

**Definition.** Multi-cloud by history is the use of several providers because of acquisitions, past choices or teams acting alone.

**Purpose.** Recognizing it leads to a decision to keep, consolidate or govern.

**What it includes.** Inventories of accounts in all providers. Costs and risks per provider. Consolidation plans where no reason exists. Governance through the same landing zone principles.

**Why it is needed.** The retailer’s online division kept its analytics with a second provider until its contract ended in year 2. The *Enterprise Cloud Strategy Handbook*, <a href="ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a> (Sourcing Models and Provider Selection), tells the story. History is a reason to decide, not a reason to keep.

**Example.** The retailer used a primary provider with exit plans for important services. A European provider was kept for recovery and analytics scenarios.

> [!WARNING]
>
> ### Common Pitfall
>
> Split across providers for its own sake. A team runs its front end on one provider and its database on another to “avoid lock-in”. Every request crosses providers, latency doubles and transfer charges grow. Split by solution, not by layer, unless the reason is strong.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a solution runs when the enterprise has a primary and a second provider.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Primary provider with a tested exit plan | Most solutions | Simplest; exit evidence needed |
> | Second provider | Sovereignty or a distinctive service requires it | Meets the need; second operating model |
> | Both, active | A few critical services with strong reasons | Highest resilience; highest cost |

<a id="sec-abstraction-layers"></a>

## 21.2 Abstraction Layers

Abstraction layers hide provider differences behind common interfaces. This section describes where they help and where they hurt. <a href="#fig-21-2">Figure 21.2</a> separates what the retailer keeps portable by decision from the provider services it accepts.



<a id="fig-21-2"></a>

![What the retailer keeps portable by decision, what provider services it accepts, and the per-provider code modules beneath both](../../assets/diagrams/rendered/ch21-layers.png)

*Figure 21.2: What the retailer keeps portable by decision, what provider services it accepts, and the per-provider code modules beneath both*



<a id="sec_21_2_1"></a>

### 21.2.1 Abstraction Layers

**Definition.** Abstraction layers are interfaces that let solutions use infrastructure without depending directly on one provider’s services.

**Purpose.** They reduce the work of moving between providers.

**What it includes.** Infrastructure code with provider modules behind common interfaces. Container platforms. Open-source databases and engines. Standard protocols and APIs. Application libraries that wrap provider services.

**Why it is needed.** Each abstraction reduces the cost of moving and adds a cost every day. The question is which layers are worth abstracting.

<a id="sec_21_2_2"></a>

### 21.2.2 Infrastructure Code across Providers

**Definition.** Infrastructure code across providers uses one tool and common module interfaces for resources in several providers.

**Purpose.** It gives teams one way to describe infrastructure everywhere.

**What it includes.** Tools that support many providers. Modules per provider with similar inputs. Shared policies and pipelines. Provider-specific details inside modules (the *Infrastructure Engineering Handbook*).

**Why it is needed.** One tool does not make resources portable; each provider’s module is still different. It does make skills, pipelines and policies portable.

<a id="sec_21_2_3"></a>

### 21.2.3 Portable Data Engines

**Definition.** Portable data engines are databases and processing engines that run on any provider, such as open-source relational engines and open table formats.

**Purpose.** They make data platforms movable.

**What it includes.** Open-source relational engines available as managed services on several providers. Open table formats on object storage. Processing engines that read them. Exports in open formats.

**Why it is needed.** Data in an open format and engine can be read anywhere. Data in a proprietary service needs conversion before it can move.

<a id="sec_21_2_4"></a>

### 21.2.4 The Lowest Common Denominator

**Definition.** The lowest common denominator is the risk that abstraction limits solutions to features every provider offers.

**Purpose.** It names the main cost of abstraction.

**What it includes.** Features not used because one provider lacks them. Managed services replaced by self-run software. Extra engineering for portability layers. Slower adoption of new services.

**Why it is needed.** Solutions abstracted to the lowest common denominator lose much of the value of the cloud. Abstract where the exit risk is high; use managed services freely elsewhere.

<a id="sec_21_2_5"></a>

### 21.2.5 Choosing What to Abstract

**Definition.** Choosing what to abstract selects the layers of a solution that must be portable, based on risk and cost.

**Purpose.** It focuses portability effort where it pays.

**What it includes.** Data formats and engines for important data. Compute on containers for important services. Identity through standards. Provider-specific services accepted for non-critical parts. Decisions recorded per solution.

**Why it is needed.** The retailer’s portable services used Kubernetes, an open-source relational engine and open table formats. Other services used managed services freely (the *Enterprise Cloud Strategy Handbook*, <a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a> (Concentration, Exit and Provider Risk)).

<a id="tbl-21-1"></a>



Table 21.1: Market examples of portable infrastructure code and open table formats (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Infrastructure code | <span data-product="crossplane">Crossplane</span>, <span data-product="opentofu">OpenTofu</span>, <span data-product="pulumi">Pulumi</span>, <span data-product="terraform">Terraform</span> | Language, state handling, licence and provider coverage differ |
| Open table formats | <span data-product="apache-iceberg">Apache Iceberg</span>, <span data-product="delta-lake">Delta Lake</span> | Engine support, governance features and ecosystem differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The order platform’s portability decision covered its order database engine, its containers and its order archive format. Queues, functions and the CDN used provider services.

> [!WARNING]
>
> ### Common Pitfall
>
> The portable platform nobody uses. A team builds an abstraction over three providers’ queues. It takes nine months, supports only basic features and is used by one service. Abstract only where the exit risk justifies it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a tier 1 solution’s database is made portable.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Open-source engine as a managed service | Exit plan requires portability | Portable data; some provider features unused |
> | Provider’s proprietary engine with export tested | Exit risk accepted | Best features; conversion on exit |
> | Self-run engine on Kubernetes | Strong portability need, skilled team | Portable; operations burden |

<a id="sec-kubernetes-portability"></a>

## 21.3 Kubernetes as a Portability Layer

Kubernetes is the most common portability layer for compute. This section describes what it makes portable and what it does not. <a href="#fig-21-3">Figure 21.3</a> separates what Kubernetes makes portable from what stays provider-specific.



<a id="fig-21-3"></a>

![What Kubernetes makes portable and what stays provider-specific](../../assets/diagrams/rendered/ch21-k8sport.png)

*Figure 21.3: What Kubernetes makes portable and what stays provider-specific*



<a id="sec_21_3_1"></a>

### 21.3.1 What Kubernetes Makes Portable

**Definition.** What Kubernetes makes portable is the set of workload definitions, tools and skills that work the same on any conformant cluster.

**Purpose.** It shows the real benefit of Kubernetes for portability.

**What it includes.** Workload manifests and packaging. Deployment pipelines and tools. Gateway API routes (<a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>). Network policies. Observability agents. Skills of the teams.

**Why it is needed.** A service defined in Kubernetes resources can run on another provider’s cluster with little change to its own definition.

<a id="sec_21_3_2"></a>

### 21.3.2 What Stays Provider-Specific

**Definition.** What stays provider-specific are the integrations between clusters and the provider’s services.

**Purpose.** It shows where moving still takes work.

**What it includes.** Storage classes and volumes. Load balancer integration. Workload identity integration with cloud services. Node types and accelerators. Network plugins and addressing. Managed services the workloads call.

**Why it is needed.** Moving a cluster’s workloads is quick; moving its integrations takes weeks. Designs keep integrations in modules that can be swapped.

<a id="sec_21_3_3"></a>

### 21.3.3 Conformance and Distributions

**Definition.** Conformance and distributions describe whether a cluster offers the standard Kubernetes API and which extras it adds.

**Purpose.** They decide whether workloads move without changes.

**What it includes.** Conformance programmes for distributions. Managed services on each provider. Extras: operators, add-ons, provider controllers. Version differences between providers.

**Why it is needed.** Conformant clusters accept the same manifests. Extras and version skew are where differences creep in.

<a id="sec_21_3_4"></a>

### 21.3.4 Fleets across Providers

**Definition.** Fleets across providers manage clusters on several providers and locations as one estate.

**Purpose.** They give consistent policies and deployments across providers.

**What it includes.** <span data-term="fleet-management">Fleet management</span> tools (<a href="ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">Chapter 6</a>). GitOps with one repository for many clusters. Policies applied everywhere. Central observability. Identity federation across providers.

**Why it is needed.** Two providers with two operating models double the work. One fleet model halves it.

<a id="sec_21_3_5"></a>

### 21.3.5 Limits of Kubernetes Portability

**Definition.** Limits of Kubernetes portability are the parts of a solution that Kubernetes does not move: data, managed services, networks and operations.

**Purpose.** They keep expectations realistic.

**What it includes.** Databases and storage. Managed queues and functions. Identity and keys. Network connectivity and DNS. Operational processes and support.

**Why it is needed.** Kubernetes makes compute portable. Solutions are more than compute.

**Example.** From year 3, the retailer’s shared clusters and its test cluster on the European provider used one GitOps repository and one set of policies.

> [!WARNING]
>
> ### Common Pitfall
>
> Portable on paper. A team claims its service is portable because it runs on Kubernetes. Its manifests use provider-specific storage classes, annotations and identity bindings throughout. Keep provider integrations in replaceable modules and test on a second cluster.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much of a solution’s Kubernetes configuration is provider-neutral.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Workloads neutral, integrations in provider modules | Exit risk matters | Movable; module discipline |
> | Provider-specific throughout | Exit risk accepted | Simplest now; rework on exit |
> | Neutral including self-run storage and balancers | Strong portability need | Most portable; heavy operations |

<a id="sec-data-gravity-portability"></a>

## 21.4 Data Gravity and Portability

Data is heavy. This section describes how data shapes multi-cloud designs. <a href="#fig-21-4">Figure 21.4</a> moves work to the data and results rather than raw data.



<a id="fig-21-4"></a>

![Data gravity: move work to data, move results rather than raw data](../../assets/diagrams/rendered/ch21-gravity.png)

*Figure 21.4: Data gravity: move work to data, move results rather than raw data*



<a id="sec_21_4_1"></a>

### 21.4.1 Data Gravity

**Definition.** <span data-term="data-gravity">Data gravity</span> is the tendency of applications and services to move towards large data sets, because moving data is slow and costly.

**Purpose.** It explains why data decides where work runs.

**What it includes.** Volumes of data. Transfer time and charges. Latency between data and processing. Copies and their consistency. Regulation on where data may go.

**Why it is needed.** A workload in one provider that reads terabytes from another pays transfer charges and waits. Placing work near data avoids both.

<a id="sec_21_4_2"></a>

### 21.4.2 Moving Results, Not Raw Data

**Definition.** Moving results, not raw data, means processing data where it lives and transferring only aggregates, features or outputs.

**Purpose.** It reduces transfer volumes between providers.

**What it includes.** Aggregations before transfer. Feature sets for models. Incremental changes rather than full copies. Compression. Clear contracts for the transferred data.

**Why it is needed.** Raw data may be a hundred times larger than what the other side needs. Moving only what is needed changes the economics.

<a id="sec_21_4_3"></a>

### 21.4.3 Portable Data Formats

**Definition.** Portable data formats are open file and table formats that any provider’s engines can read.

**Purpose.** They keep data movable and readable without conversion.

**What it includes.** Open file formats for analytics. Open table formats with schemas and history. Standard exports for databases. Catalogues that describe data across providers.

**Why it is needed.** Data in open formats can be copied and read anywhere. The *Data Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems) (Distributed Data Systems), describes the formats.

<a id="sec_21_4_4"></a>

### 21.4.4 Data Exit Evidence

**Definition.** Data exit evidence shows that data can be extracted and used outside the current provider in the time the exit plan requires.

**Purpose.** It makes data exit plans credible.

**What it includes.** Regular exports to another provider or location. Restore and query tests on the exported data. Times measured against the plan. Contracts on export assistance.

**Why it is needed.** The retailer’s first yearly restore test at a European provider took 31 hours against a 24-hour target. The *Enterprise Cloud Strategy Handbook*, <a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a> (Concentration, Exit and Provider Risk), describes the test. Evidence shows the gap.

<a id="sec_21_4_5"></a>

### 21.4.5 Residency across Providers

**Definition.** Residency across providers ensures that data copied between providers stays within permitted locations and controls.

**Purpose.** It keeps multi-cloud designs lawful.

**What it includes.** Regions in permitted areas in both providers. Encryption with enterprise-controlled keys. Transfer paths that stay in the area. Records of copies.

**Why it is needed.** A second provider is a second processor of the data. Contracts and controls must cover it.

**Example.** The order archive was kept in an open table format in object storage. Its daily export to a European provider supported the exit plan.

> [!WARNING]
>
> ### Common Pitfall
>
> The raw copy. A team copies all order events to a second provider every night for one weekly report. Transfer charges exceed the cost of the report’s compute ten times over. Move results, not raw data.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a workload in a second provider gets its data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Aggregated or incremental data, transferred on schedule | Most analytics | Low transfer; data contracts needed |
> | Full copy kept in sync | Exit or recovery requires full data | Complete; high transfer and storage |
> | Remote queries across providers | Small, occasional queries | No copies; latency and charges per query |

<a id="sec-cost-of-portability"></a>

## 21.5 The Cost of Portability

Portability has a price. This section describes how to account for it. <a href="#fig-21-5">Figure 21.5</a> weighs the cost of portability against the risk it reduces.



<a id="fig-21-5"></a>

![The cost of portability against the risk it reduces](../../assets/diagrams/rendered/ch21-portcost.png)

*Figure 21.5: The cost of portability against the risk it reduces*



<a id="sec_21_5_1"></a>

### 21.5.1 Engineering Cost

**Definition.** Engineering cost is the effort spent on making and keeping a solution portable.

**Purpose.** It is the most visible part of the cost.

**What it includes.** Abstraction layers and modules. Testing on more than one provider. Pipelines for several targets. Documentation of differences. Ongoing maintenance as providers change.

**Why it is needed.** Portability is not a one-time project. Every provider change and every new feature needs work on each target.

<a id="sec_21_5_2"></a>

### 21.5.2 Features Given Up

**Definition.** Features given up are provider capabilities a solution does not use because they would reduce portability.

**Purpose.** They are a hidden cost of portability.

**What it includes.** Managed services replaced by portable engines. Proprietary features of databases and analytics unused. Slower adoption of new services. Lower productivity for teams.

**Why it is needed.** The cost of a feature not used rarely appears in a budget. It shows as slower delivery and more operational work.

<a id="sec_21_5_3"></a>

### 21.5.3 Operating Two Models

**Definition.** Operating two models is the cost of running operations, security and skills for more than one provider.

**Purpose.** It is usually the largest ongoing cost of multi-cloud.

**What it includes.** Two landing zones. Two sets of guardrails and identity integrations. Training for both. Monitoring and incident processes covering both. Contracts and vendor management.

**Why it is needed.** A second provider used for one workload still needs a landing zone, guardrails and on-call skills.

<a id="sec_21_5_4"></a>

### 21.5.4 Pricing Portability Decisions

**Definition.** Pricing portability decisions compares the cost of portability with the risk it reduces.

**Purpose.** It makes portability a business decision.

**What it includes.** Estimated cost of portability per solution. Estimated cost and likelihood of an exit or a provider failure. Regulatory requirements that make some portability mandatory. Options ranked by cost and risk reduced.

**Why it is needed.** Portability for every solution costs too much; portability for none leaves exit plans empty. Pricing per solution finds the balance.

<a id="sec_21_5_5"></a>

### 21.5.5 Portability Tests

**Definition.** Portability tests move a real workload to another provider periodically to prove that it can move.

**Purpose.** They turn portability from a claim into evidence.

**What it includes.** A chosen workload and target. A plan with success criteria. Measured time and cost. Findings and fixes. Repetition on a schedule.

**Why it is needed.** Portability decays as teams adopt new features. Regular tests show how much.

**Example.** The retailer priced portability for its six important business services and applied it to the services in their critical paths.

> [!WARNING]
>
> ### Common Pitfall
>
> Portability for everything. A strategy requires every solution to be portable. Teams spend a year on abstractions and deliver little else. Price portability per solution and layer.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which solutions are made portable.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Solutions in important business services’ critical paths | Exit plans required for them | Focused cost; others locked in |
> | All solutions | Very high concentration concern | Broad portability; very high cost |
> | None, contracts only | Low regulatory pressure | No cost; weak exit evidence |

<a id="sec-analytics-second-cloud"></a>

## 21.6 Worked Example — Running One Analytics Workload in a Second Cloud

**Context and constraints.** In year 3 the board asked for evidence that important analytics could run outside the primary provider. The weekly demand forecasting job fed replenishment planning. It ran on the data platform in the primary cloud, read the order archive and produced forecasts per store and product. The European provider already held the daily exports for the exit plan.

**Approach.** The architect planned to run the forecasting job weekly on the European provider for a quarter.

<a id="tbl-21-2"></a>



Table 21.2: The forecasting job’s design on the second provider

| Layer | Design on the second provider |
|:---|:---|
| Compute | Managed Kubernetes cluster from the same GitOps repository |
| Data | Open table format tables from the daily exports |
| Identity | Federation from the enterprise directory; workload identity on the cluster |
| Network | Private link through the exchange from the colocation hubs (<a href="ch11-connectivity-patterns.md#sec-connectivity-patterns">Chapter 11</a>) |
| Results | Forecasts written back to the primary data platform |



**Decisions.** The job’s containers and manifests stayed the same. Storage and identity integrations came from provider modules. <a href="#fig-21-6">Figure 21.6</a> shows analytics in a second cloud and the raw data transfer that was fixed.



<a id="fig-21-6"></a>

![Analytics in a second cloud. Dashed arrows: the raw data transfer and its fix](../../assets/diagrams/rendered/ch21-secondcloud.png)

*Figure 21.6: Analytics in a second cloud. Dashed arrows: the raw data transfer and its fix*



**Failure scenario.** The first weekly forecast run took 14 hours instead of four. It was the forecast, not the retraining (the *Enterprise Cloud Strategy Handbook*, <a href="ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a> (AI and Accelerated Infrastructure Strategy)). The job also read six terabytes of clickstream events, which were not in the exports, directly from the primary provider’s storage. Transfer charges for that one run were larger than the job’s monthly compute cost.

**Outcome.** The data platform built the clickstream features in the primary cloud, about 200 GB a week, and added them to the export. The job then ran in four and a half hours on the second provider. Over the quarter, the weekly cost was about 10 % higher than in the primary cloud. The run became the exit plan’s evidence for analytics, repeated every year.

> [!NOTE]
>
> ### Review Checklist — Multi-Cloud and Portable Solutions
>
> - □ Each solution records why it uses one provider or several.
> - □ Portability is decided per layer, with the cost priced against the risk.
> - □ Important data is kept in open formats and engines where exit plans require it.
> - □ Kubernetes workloads are provider-neutral; integrations sit in replaceable modules.
> - □ Work runs near data, and only results or features cross providers.
> - □ A second provider has a landing zone, guardrails and operations before workloads arrive.
> - □ Data copied between providers stays within permitted locations.
> - □ A real workload is moved periodically as portability evidence.

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- Use more than one provider for clear reasons: exit, sovereignty, distinctive services or decided history.
- Abstract the layers where exit risk is high; use managed services freely elsewhere.
- Kubernetes makes compute portable; data, integrations and operations still need work.
- Data gravity means moving work to data and results across providers.
- Portability costs engineering, features and a second operating model; price it and test it.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  Which of your solutions would you need to move in an exit, and could you?
2.  What would it cost to make your most important solution portable?
3.  Which provider-specific integrations sit inside your Kubernetes manifests?
4.  How much raw data crosses between your providers, and could results cross instead?
5.  When did you last run a real workload on your second provider?

<a id="sec_21_8"></a>

## 21.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy): multi-cloud at enterprise level.
- *Data Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems) (Distributed Data Systems): data across locations and formats.
- *Solutions Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_ch_18) (Architecture Evolution and Economics): economics of architecture choices.
- <span data-source="iso-iec-19941-1">ISO/IEC 19941-1:2026</span>: cloud interoperability and portability.

---

← [20. Migrating Workloads](ch20-migrating-workloads.md) · [Contents](../../README.md) · [22. Documenting Infrastructure Architecture](ch22-documenting-infrastructure.md) →
