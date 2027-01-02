← [2. Infrastructure Requirements](ch02-infrastructure-requirements.md) · [Contents](../../README.md) · [4. Reference Architectures and Well-Architected Reviews](ch04-reference-architectures-and-well-architected-reviews.md) →

<a id="sec-cloud-service-models"></a>

# 3. Cloud Service Models and Building Blocks

Cloud providers sell the same capability at several levels of abstraction. A database can be a virtual machine with database software, a managed database service or a serverless data store billed per request. Each level shifts work and control between the provider and the customer. This chapter describes the service models and the regions, zones and edge locations they run in. It covers managed services and shared responsibility, service limits and quotas, and how to choose the level of abstraction. It closes with the retailer rebuilding product search on managed services.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution team must choose between running software itself and using a managed service.
> - A design assumes a region has every service it needs, and nobody has checked.
> - An incident shows that the provider and the team each thought the other owned a task.
> - A service stops scaling at a limit nobody knew about.
> - Teams argue about serverless as a matter of taste rather than fit.

> [!TIP]
>
> ### Key Takeaway
>
> Higher levels of abstraction move operational work to the provider and narrow the customer’s control. Regions and zones set the failure domains a design can use. Every managed service has a shared responsibility split and limits that the design must respect. The right level is the highest one that meets the solution’s requirements and constraints.

<a id="sec-service-models"></a>

## 3.1 IaaS, PaaS, Serverless and SaaS

Cloud services are grouped by how much of the stack the provider runs. This section describes the models and what each leaves to the customer. <a href="#fig-3-1">Figure 3.1</a> draws the line above which the customer runs the stack in each service model.



<a id="fig-3-1"></a>

![Service models by how much of the stack the provider runs; the customer runs everything above the line](../../assets/diagrams/rendered/ch03-models.png)

*Figure 3.1: Service models by how much of the stack the provider runs; the customer runs everything above the line*



<a id="sec_3_1_1"></a>

### 3.1.1 Infrastructure as a Service

**Definition.** Infrastructure as a service (IaaS) provides virtual machines, disks and networks that the customer configures and runs.

**Purpose.** It offers the most control and the closest match to on-premises infrastructure.

**What it includes.** Virtual machines in many sizes. Block storage and snapshots. Virtual networks, load balancers and firewalls. Images and templates. Customer work: operating systems, patching, middleware, scaling and recovery. The service models follow <span data-source="nist-sp-800-145">NIST SP 800-145</span> and <span data-source="iso-iec-22123-1">ISO/IEC 22123-1:2023</span>.

**Why it is needed.** IaaS suits software that needs a full operating system or server-based licences. It also suits migrations that move servers as they are. It keeps most operational work with the customer.

<a id="sec_3_1_2"></a>

### 3.1.2 Platform as a Service and Managed Services

**Definition.** Platform as a service (PaaS) and managed services provide a runtime or a component that the provider operates, such as a database.

**Purpose.** They remove routine operational work while leaving the customer in charge of configuration and data.

**What it includes.** Managed databases, caches, queues and search services. Managed Kubernetes and container services. Application platforms. Provider work: patching, backups, failover and scaling within limits. Customer work: configuration, schema, access, data and capacity choices.

**Why it is needed.** Managed services remove a large share of operational work. They also limit versions, extensions and tuning, and they tie the solution more closely to one provider.

<a id="sec_3_1_3"></a>

### 3.1.3 Serverless Services

**Definition.** Serverless services run code or store data without the customer choosing or managing servers, and bill for use rather than for capacity.

**Purpose.** They fit work that is event-driven, bursty or small.

**What it includes.** Functions triggered by events. Serverless containers that scale to zero. Serverless databases and storage billed per request. Event routing and workflow services. Limits on execution time, memory and concurrency. <a href="ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a> covers serverless compute choices.

**Why it is needed.** Serverless costs little at low or irregular load and can cost more than reserved capacity at steady high load. Cold starts and limits must fit the latency and duration requirements.

<a id="sec_3_1_4"></a>

### 3.1.4 Software as a Service

**Definition.** Software as a service (SaaS) provides a complete application that the provider runs and the customer configures and uses.

**Purpose.** It removes infrastructure work entirely for standard functions.

**What it includes.** Business applications, such as finance, human resources or service management. Integration through APIs and events. Configuration, identity integration and data exports as the customer’s work. Provider dependence for availability and recovery.

**Why it is needed.** SaaS takes infrastructure off the architect’s list, but its integration, identity and data paths stay on it. A SaaS service in the critical path of a solution belongs in the resilience view.

<a id="sec_3_1_5"></a>

### 3.1.5 Mixing Models in One Solution

**Definition.** Mixing models in one solution means using different service models for different components of the same solution.

**Purpose.** It lets each component sit at the level that suits it.

**What it includes.** A web front end on serverless containers. Order services on managed Kubernetes. A managed relational database. A SaaS payment provider. A legacy component on virtual machines during transition.

**Why it is needed.** Most solutions mix models. The design must show where each component sits, because responsibilities and limits differ by model.

**Example.** The retailer’s order platform used four models: managed Kubernetes for order services, a managed relational database, serverless functions for notifications and a SaaS payment provider. Search stayed on 12 virtual machines until month 20. Four virtual machines for invoices and carrier file transfer stayed into year 3 (<a href="ch23-evolving-cloud-solutions.md#sec-evolving-solutions">Chapter 23</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Lifting and shifting forever. A team moves virtual machines to IaaS as a first step and never takes a second. Patching and backup work stays the same, and cloud costs rise. Plan the next step when choosing IaaS.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the default service model for new components.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed services first | Teams want less operational work and accept provider ties | Less toil; less control and portability |
> | Containers on a managed platform | Portability and consistent operations matter | Portable runtime; more work than managed services |
> | IaaS | Software needs full control or server-based licences | Most control; most operational work |

*Developed as a case:* [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html).

<a id="sec-regions-zones-edge"></a>

## 3.2 Regions, Zones and Edge Locations

Cloud services run in places with defined failure boundaries. This section describes regions, zones and edge locations and how designs use them. <a href="#fig-3-2">Figure 3.2</a> shows a region with three zones and the edge locations in front of it.



<a id="fig-3-2"></a>

![Regions contain zones with separate power and network; edge locations sit near users](../../assets/diagrams/rendered/ch03-regions.png)

*Figure 3.2: Regions contain zones with separate power and network; edge locations sit near users*



<a id="sec_3_2_1"></a>

### 3.2.1 Regions

**Definition.** A cloud <span data-term="cloud-region">region</span> is a geographic area where a provider runs a group of data centres with its own set of services.

**Purpose.** It decides where data lives and what latency users get.

**What it includes.** Location and jurisdiction. Services available, which differ between regions. Prices, which also differ. Number of zones. Paired or nearby regions for recovery. New regions and retired services announced by the provider.

**Why it is needed.** Regions are not equal. A design that works in one region may lack a service in the recovery region. Check service availability in every region the design uses.

<a id="sec_3_2_2"></a>

### 3.2.2 Availability Zones

**Definition.** An availability <span data-term="availability-zone">zone</span> is an isolated location within a region with independent power, cooling and network.

**Purpose.** It lets designs survive the loss of a data centre without leaving the region.

**What it includes.** Usually three or more zones per region. Low latency between zones, suitable for synchronous replication. Zonal services, which live in one zone, and regional services, which span zones. Charges for traffic between zones at some providers.

**Why it is needed.** Zones protect against facility failures, not against regional control-plane failures or software faults. Designs that need more must use a second region (<a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>).

<a id="sec_3_2_3"></a>

### 3.2.3 Edge Locations

**Definition.** Edge locations are provider sites near users that run content delivery, DNS, protection and small compute functions.

**Purpose.** They reduce latency and absorb attacks before traffic reaches a region.

**What it includes.** Content caches. Authoritative DNS. Web application firewalls and distributed denial-of-service protection. Small functions at the edge. Many more locations than regions. Chapter 13 covers edge delivery.

**Why it is needed.** Edge locations handle traffic for many customers at once. They improve latency and protection but add a dependency that appears in the traffic and resilience views.

<a id="sec_3_2_4"></a>

### 3.2.4 Local and Extended Zones

**Definition.** Local and extended zones are small provider sites in cities or customer premises that run a subset of services close to users.

**Purpose.** They serve latency-sensitive or residency-bound workloads that a region cannot.

**What it includes.** Provider zones in metropolitan areas. Provider hardware in customer sites. A small set of services. Links back to a parent region. <a href="ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">Chapter 9</a> covers hybrid and edge solutions.

**Why it is needed.** These zones carry only part of the service catalogue and depend on their parent region for some functions. Design for that dependency.

<a id="sec_3_2_5"></a>

### 3.2.5 Choosing Regions for a Solution

**Definition.** Choosing regions for a solution is the decision on which regions host its primary and recovery deployments.

**Purpose.** It balances residency, latency, services, cost and recovery.

**What it includes.** Regions allowed by residency rules. Latency to users and to other systems, such as colocation hubs. Services available in each. Distance between primary and recovery regions. Grid carbon intensity, when sustainability matters. The enterprise’s standard regions.

**Why it is needed.** Most enterprises standardize on a small set of regions. Using the standard set keeps network links, landing zone features and skills in one place.

**Example.** The retailer used two EU regions of its primary provider, each with three zones. Before the order platform design, the architect found that the second region lacked one managed message service used in the first; the design switched to a service available in both.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming a service exists everywhere. A design uses a managed service in the primary region. During a recovery test the team finds it missing in the second region. Check every region in the design.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how many zones a production service should use.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Three zones | Important services with zone-level failures to survive | Strong availability; some cross-zone traffic costs |
> | Two zones | Services with moderate needs where three cost too much | Survives one zone; less capacity margin |
> | One zone with fast rebuild | Non-critical or batch services | Cheapest; downtime when the zone fails |

<a id="sec-shared-responsibility"></a>

## 3.3 Managed Services and Shared Responsibility

Every cloud service splits work between provider and customer. This section describes the split and how to make it explicit in a design. <a href="#fig-3-3">Figure 3.3</a> shows the responsibility split moving upward as services become more managed.



<a id="fig-3-3"></a>

![Shared responsibility: the split moves upward as services become more managed](../../assets/diagrams/rendered/ch03-shared.png)

*Figure 3.3: Shared responsibility: the split moves upward as services become more managed*



<a id="sec_3_3_1"></a>

### 3.3.1 The Shared Responsibility Model

**Definition.** The <span data-term="shared-responsibility-model">shared responsibility model</span> is the division of tasks between a cloud provider and its customer for each service.

**Purpose.** It makes clear who must do what to keep a service secure and running.

**What it includes.** Provider tasks: facilities, hardware, network, virtualization and, for managed services, the platform software. Customer tasks: data, identity and access, configuration, network exposure and use of the service’s features. Shared tasks, such as patching windows or backup settings.

**Why it is needed.** Most cloud security incidents come from the customer’s side of the split: open storage, weak access, unpatched machines. Knowing the split per service shows where to focus.

<a id="sec_3_3_2"></a>

### 3.3.2 Responsibilities in Managed Services

**Definition.** Responsibilities in managed services are the tasks a managed service leaves to the customer despite the provider operating it.

**Purpose.** They prevent the belief that “managed” means “nothing to do”.

**What it includes.** Choosing versions and upgrade windows. Enabling backups and setting retention. Configuring failover and replicas. Setting access and network exposure. Monitoring the service’s limits and health. Testing recovery.

**Why it is needed.** A managed database without enabled backups is managed and unrecoverable. The design must state each customer task and who on the team owns it.

<a id="sec_3_3_3"></a>

### 3.3.3 A Responsibility Matrix

**Definition.** A responsibility matrix lists each service in a solution and assigns its tasks to the provider, the platform team or the solution team.

**Purpose.** It turns the shared model into named owners.

**What it includes.** Rows for services. Columns for tasks: patching, backup, failover, scaling, access, monitoring, recovery testing. An owner in each cell. Links to runbooks and policies. Updates when services change.

**Why it is needed.** The matrix exposes three-way gaps. Many tasks fall between provider, platform team and solution team; the matrix forces someone to own them.

<a id="sec_3_3_4"></a>

### 3.3.4 Provider Service Levels

**Definition.** Provider service levels are the availability commitments a provider makes for each service, usually with credits when missed.

**Purpose.** They show what the provider promises, not what the solution will achieve.

**What it includes.** Monthly availability percentages per service. Conditions, such as deployment across zones. Credits rather than compensation. Exclusions. Combined availability when a solution depends on several services.

**Why it is needed.** A provider’s service level is a floor for planning, not a design. A solution chaining five services at 99.9 % each cannot promise 99.9 % without redundancy.

<a id="sec_3_3_5"></a>

### 3.3.5 Provider Changes and Retirements

**Definition.** Provider changes and retirements are updates, deprecations and end-of-life notices for cloud services and versions.

**Purpose.** They keep a design from relying on something that will disappear.

**What it includes.** Version end-of-life dates for databases, runtimes and Kubernetes. Retirement notices for older services. Notice periods agreed in contracts (the *Enterprise Cloud Strategy Handbook*, <a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a> (Business Cases, Contracts and Licensing)). A calendar of upcoming changes per solution. Owners for each upgrade.

**Why it is needed.** Managed services force upgrades on the provider’s schedule. A design that tracks those dates plans upgrades; one that does not meets them as incidents.

**Example.** The order platform’s responsibility matrix had 12 services and 7 tasks each. It found that nobody owned testing restores of the managed database; the solution team took the task and added a monthly test.

> [!WARNING]
>
> ### Common Pitfall
>
> Managed means done. A team uses a managed cache and assumes the provider backs it up. A failure loses the cache’s session data and every customer is logged out. Read the responsibility split for each service.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who owns customer-side tasks for shared managed services.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The platform team for all consumers | Services offered as platform products | Consistent; platform team becomes a bottleneck |
> | Each solution team | Services used by one solution | Clear ownership; duplicated effort across teams |
> | Split by task in a matrix | Mixed use across teams | Precise; needs upkeep |

<a id="sec-limits-and-quotas"></a>

## 3.4 Service Limits and Quotas

Every cloud service has limits, some adjustable and some fixed. This section describes how to find them, design around them and manage them. <a href="#fig-3-4">Figure 3.4</a> shows limits found, designed within and watched before they bite.



<a id="fig-3-4"></a>

![Limits and quotas: find them, design within them and watch them before they bite](../../assets/diagrams/rendered/ch03-quotas.png)

*Figure 3.4: Limits and quotas: find them, design within them and watch them before they bite*



<a id="sec_3_4_1"></a>

### 3.4.1 Service Limits

**Definition.** A service limit is a maximum that a cloud service enforces, such as the number of instances, connections or requests per second.

**Purpose.** It sets boundaries that no amount of scaling can pass.

**What it includes.** Fixed limits set by the service’s design, such as maximum database size or message size. Rate limits on APIs. Limits per account, per region or per resource. Limits documented by the provider, often on separate pages.

**Why it is needed.** Fixed limits must shape the design. A queue with a maximum message size needs payloads stored elsewhere; a database with a size limit needs partitioning before it fills.

<a id="sec_3_4_2"></a>

### 3.4.2 Quotas

**Definition.** A <span data-term="service-quota">service quota</span> is an adjustable limit that a provider sets per account or region, raised on request.

**Purpose.** It protects providers and customers from runaway use while allowing growth.

**What it includes.** Default quotas for compute cores, accelerators, addresses and services. Increase requests and their approval times. Quotas per account, which multiply with many accounts. Quotas for scarce resources, such as accelerators, which may be refused.

**Why it is needed.** Quota increases can take days or be refused for scarce resources. Autoscaling stops at the quota without warning unless usage is monitored.

<a id="sec_3_4_3"></a>

### 3.4.3 Designing within Limits

**Definition.** Designing within limits is shaping a solution so that its expected peak and growth stay below the limits that apply.

**Purpose.** It avoids designs that fail as they succeed.

**What it includes.** A list of the limits that matter for each service in the design. Expected usage at peak and at the end of the design life. Partitioning across accounts, regions or instances when a limit is too low. Batching or caching to reduce request rates.

**Why it is needed.** Limits matter most at peak and during recovery, when usage jumps. A recovery that starts hundreds of instances at once can hit a quota in the recovery region.

<a id="sec_3_4_4"></a>

### 3.4.4 Quotas in the Recovery Region

**Definition.** Quotas in the recovery region are the adjustable limits that must be raised in advance for a solution to fail over.

**Purpose.** They make recovery capacity available when it is needed.

**What it includes.** Compute, address and service quotas in the second region matching the primary’s peak. Reserved or committed capacity when quotas are not enough. Tests that start the full recovery footprint. Reviews when the primary grows.

**Why it is needed.** Recovery regions often run at small scale with default quotas. On the day of a failover, the quota request queue is the wrong place to discover the gap.

<a id="sec_3_4_5"></a>

### 3.4.5 Monitoring Usage against Limits

**Definition.** Monitoring usage against limits is tracking how close each account and service is to its limits and alerting before they are reached.

**Purpose.** It turns limits from surprises into planned work.

**What it includes.** Usage reports from provider tools. Alerts at thresholds, such as 70 % and 90 %. Owners for each alert. Regular reviews of quotas against growth forecasts. Requests raised weeks ahead of seasonal peaks.

**Why it is needed.** Limit alerts belong with capacity planning, not with incident response. A quota raised in October avoids an incident in December.

**Example.** The retailer listed 23 limits that mattered for the order platform. Four quotas in the second region were below the primary’s peak; the team raised them before the first failover test.

> [!WARNING]
>
> ### Common Pitfall
>
> Scaling into a wall. A promotion drives traffic up and the autoscaler requests more instances. The account’s core quota stops it at 60 % of what is needed. Monitor quotas and raise them before peaks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle a fixed limit that the expected load will exceed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Partition across instances or accounts | Load can be split by key or tenant | Scales past the limit; adds complexity |
> | Choose another service | An alternative has higher limits and fits | Removes the limit; may cost migration and features |
> | Reduce usage by design | Batching or caching can cut usage | Keeps the service; may add latency |

*Developed as a case:* [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html).

<a id="sec-choosing-abstraction"></a>

## 3.5 Choosing the Level of Abstraction

The choice of service level shapes operations, cost and portability for years. This section describes a method for choosing it. <a href="#fig-3-5">Figure 3.5</a> picks the highest level of abstraction that meets the requirements.



<a id="fig-3-5"></a>

![Choosing the level of abstraction: highest level that meets requirements and constraints](../../assets/diagrams/rendered/ch03-choose.png)

*Figure 3.5: Choosing the level of abstraction: highest level that meets requirements and constraints*



<a id="sec_3_5_1"></a>

### 3.5.1 Highest Level That Fits

**Definition.** Highest level that fits is the rule of choosing the most managed service that meets a component’s requirements and constraints.

**Purpose.** It minimizes operational work without sacrificing what matters.

**What it includes.** Start from SaaS, then serverless, then managed services, then containers, then virtual machines. Stop at the first level that meets requirements and constraints. Record the reasons for going lower.

**Why it is needed.** The rule reverses a common habit of starting from virtual machines. Each step down adds work that must be justified by a requirement.

<a id="sec_3_5_2"></a>

### 3.5.2 Control and Customization Needs

**Definition.** Control and customization needs are requirements that only a lower level of abstraction can meet.

**Purpose.** They are the legitimate reasons to choose a less managed service.

**What it includes.** Specific versions or extensions. Kernel or network tuning. Software that needs a full operating system. Hardware access, such as accelerators or local disks. Performance needs beyond managed service limits.

**Why it is needed.** Many claimed control needs are habits. Ask what fails if the managed service is used; if nothing measurable fails, the need is a preference.

<a id="sec_3_5_3"></a>

### 3.5.3 Operational Capacity

**Definition.** Operational capacity is the team’s ability to run a component at the chosen level, at all hours, over its life.

**Purpose.** It keeps teams from choosing levels they cannot operate.

**What it includes.** Skills in the technology. On-call coverage. Tools for patching, backup and monitoring. Time for upgrades. Support contracts.

**Why it is needed.** Self-run components need skills that are scarce at night. A team of four cannot run a distributed database with the reliability of a provider’s managed service.

<a id="sec_3_5_4"></a>

### 3.5.4 Cost across Levels

**Definition.** Cost across levels compares the full cost of running a component at each level of abstraction.

**Purpose.** It shows when higher levels save money and when they do not.

**What it includes.** Service charges at expected load. Staff time for operations. Licences. Data transfer. Costs that grow with scale, such as per-request charges. <a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a> covers cost-aware design.

**Why it is needed.** Managed services look expensive next to raw compute and cheap next to the staff needed to run the same software. Compare full costs, not prices.

<a id="sec_3_5_5"></a>

### 3.5.5 Portability and Lock-In

**Definition.** Portability and lock-in describe how hard it is to move a component to another provider or place at each level of abstraction.

**Purpose.** They weigh the exit cost of a choice.

**What it includes.** Open interfaces, such as standard SQL or Kubernetes APIs. Proprietary features that would need rework. Data export formats and speeds. The enterprise’s exit plans and stressed exit targets (the *Enterprise Cloud Strategy Handbook*, <a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a> (Concentration, Exit and Provider Risk)). <a href="ch21-multi-cloud-and-portable.md#sec-portable-solutions">Chapter 21</a> covers portability.

**Why it is needed.** Lock-in is a cost to weigh, not a reason to refuse every managed service. Use open interfaces where they cost little and accept proprietary ones where they save much.

**Example.** The retailer’s platform teams adopted the highest-level rule in year 1. Of 46 components designed in wave 3, 31 used managed or serverless services and 12 ran on managed Kubernetes. Three stayed on virtual machines for licence reasons.

> [!WARNING]
>
> ### Common Pitfall
>
> Self-running for portability. A team runs its own database cluster on virtual machines to avoid lock-in. It spends a third of its time on operations and has two outages in a year. Weigh portability against operational cost.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the level of abstraction for a stateful component.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed service | Standard engine meets requirements | Least operations; tied to provider features |
> | Self-run on Kubernetes | Portability or specific versions are required and skills exist | More control; heavy operational load |
> | Self-run on virtual machines | Licences or special tuning require it | Full control; most operational work |

<a id="sec-search-on-managed-services"></a>

## 3.6 Worked Example — Rebuilding Search on Managed Services

**Context and constraints.** In year 2 the retailer’s product search ran on a self-run search cluster of 12 virtual machines in the primary cloud. Two engineers spent about a third of their time on patching, scaling and index rebuilds. The cluster had failed twice during promotions in year 1. Search was part of online ordering, with a 4-hour impact tolerance.

**Approach.** The cloud and network architect applied the highest-level rule. A SaaS search product, the provider’s managed search service and a self-run cluster on Kubernetes were compared in a three-week spike.

<a id="tbl-3-1"></a>



Table 3.1: Options for the retailer’s product search

| Option | Operations | Cost per year (index) | Main constraint |
|:---|:---|:---|:---|
| SaaS search product | Least | 140 | Product data leaves the retailer’s accounts; weak custom ranking |
| Managed search service | Low | 100 | Limits on shards per domain and index size |
| Self-run cluster on Kubernetes | High | 85 plus about 0.7 of an engineer | Upgrades and scaling stay with the team |
| Current self-run cluster on virtual machines | High | 95 plus about 0.7 of an engineer | Two failures in year 1 |



**Decisions.** The team chose the managed search service in two zones of each EU region. Product data stayed in the retailer’s accounts. A design record noted the shard limit and set a partition plan by country if the index grew past 70 % of it. <a href="#fig-3-6">Figure 3.6</a> follows search to a managed service and the quota found at the first seasonal reindex.



<a id="fig-3-6"></a>

![Moving search to a managed service. Dashed arrows: the quota found during the first seasonal reindex and its fix](../../assets/diagrams/rendered/ch03-search.png)

*Figure 3.6: Moving search to a managed service. Dashed arrows: the quota found during the first seasonal reindex and its fix*



**Failure scenario.** In early December the team rebuilt the index for the new season. The rebuild needed a second copy of the index for a few hours. It hit the account’s quota on search instances, and the old index served for two days while the request was approved. The team adopted the enterprise rule: quota reviews six weeks before each seasonal peak. The *Enterprise Cloud Strategy Handbook*, <a href="ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a> (AI and Accelerated Infrastructure Strategy), sets the rule.

**Outcome.** Search ran on the managed service from month 20. Operations time fell from about a third of two engineers to a few hours a month. Search had no failures in the next two promotion seasons.

> [!NOTE]
>
> ### Review Checklist — Cloud Service Models and Building Blocks
>
> - □ Each component’s service model is chosen and recorded.
> - □ The highest level that meets requirements and constraints is the default.
> - □ Every region in the design offers the services the design uses.
> - □ Production services use the number of zones their availability target needs.
> - □ A responsibility matrix names an owner for each customer-side task.
> - □ Fixed limits shape the design, and adjustable quotas are raised ahead of need.
> - □ Quotas in the recovery region match the primary’s peak.
> - □ Provider retirement and version end-of-life dates are tracked per solution.

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- Service models range from IaaS to SaaS; each step up moves work to the provider and narrows control.
- Regions, zones and edge locations are the failure domains a design can use.
- Managed services still leave tasks to the customer, made explicit in a responsibility matrix.
- Limits and quotas shape designs and must be monitored and raised before peaks and recovery.
- Choose the highest level that meets requirements, and record reasons for going lower.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  Which of your components run at a lower level of abstraction than they need?
2.  Who owns restore testing for each of your managed databases?
3.  Which quotas in your recovery region would stop a full failover?
4.  Which provider retirement dates affect your solutions in the next year?
5.  Where does a provider’s service level appear in your availability calculations?

<a id="sec_3_8"></a>

## 3.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): service models in solution design.
- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy): enterprise choices on providers and platforms.
- <span data-source="nist-sp-800-145">NIST SP 800-145</span>: the service and deployment models.
- <span data-source="iso-iec-22123-1">ISO/IEC 22123-1:2023</span>: cloud computing vocabulary.

---

← [2. Infrastructure Requirements](ch02-infrastructure-requirements.md) · [Contents](../../README.md) · [4. Reference Architectures and Well-Architected Reviews](ch04-reference-architectures-and-well-architected-reviews.md) →
