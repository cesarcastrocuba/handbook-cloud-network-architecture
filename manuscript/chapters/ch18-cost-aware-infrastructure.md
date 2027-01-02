← [17. Performance, Capacity and Observability](ch17-performance-capacity-and-observability.md) · [Contents](../../README.md) · [19. Identity, Access and Security by Design](ch19-identity-access-and-security.md) →

<a id="sec-cost-aware-design"></a>

# 18. Cost-Aware Infrastructure Design

Every design choice in the cloud has a price that appears on a monthly bill. Choices made in a design review, such as a topology, a replication rule or a network path, set most of a solution’s cost for years. This chapter describes the cost drivers in cloud designs and unit costs per request and per order. It covers data transfer and network charges, and rightsizing and commitments in design. It ends with cost as a fitness function and a design that halved the retailer’s transfer charges.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution’s cloud bill grows faster than its business volume.
> - Nobody can say what one order, request or user costs in infrastructure.
> - Network and data transfer charges appear as a large, unexplained line.
> - Instances run at low utilization, or commitments go unused.
> - Teams want cost checked before deployment, not discovered after.

> [!TIP]
>
> ### Key Takeaway
>
> Cost is a design attribute with a target, usually a unit cost such as cost per order. Designs show their main cost drivers and the data paths that create transfer charges. Resources are sized from measured use, and commitments follow stable baselines. Cost checks run in pipelines and reviews like other fitness functions, and teams see the cost of their own solutions.

<a id="sec-cost-drivers"></a>

## 18.1 Cost Drivers in Cloud Designs

Cloud costs follow from a small number of design choices. This section describes the main drivers. <a href="#fig-18-1">Figure 18.1</a> shows the main cost drivers of a solution.



<a id="fig-18-1"></a>

![Main cost drivers in a solution design](../../assets/diagrams/rendered/ch18-drivers.png)

*Figure 18.1: Main cost drivers in a solution design*



<a id="sec_18_1_1"></a>

### 18.1.1 Cost Drivers

**Definition.** Cost drivers are the quantities in a design that determine its cost, such as instance hours, stored gigabytes, transferred gigabytes and requests.

**Purpose.** They show which design choices matter most for cost.

**What it includes.** Compute hours and sizes. Storage volume, tiers and number of copies. Data transfer between zones, regions and the internet. Requests to managed services. Telemetry and backup volumes. Licences.

**Why it is needed.** A design review that knows the top three cost drivers can make most of the useful cost decisions. Details can wait for operations.

<a id="sec_18_1_2"></a>

### 18.1.2 Compute Models and Cost

**Definition.** Compute models and cost compares the price behaviour of virtual machines, containers and serverless.

**Purpose.** It ties the choice of compute model to the load pattern (<a href="ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a>).

**What it includes.** Virtual machines and node pools billed per hour. Serverless billed per request and duration. Steady load cheaper on provisioned capacity. Spiky or low load cheaper on serverless. Spare capacity for failure as part of the cost.

**Why it is needed.** Serverless at steady high load costs more than nodes. Nodes at low load cost more than serverless. The load pattern decides.

<a id="sec_18_1_3"></a>

### 18.1.3 Storage and Copies

**Definition.** Storage and copies describes how replicas, snapshots and backups multiply storage costs.

**Purpose.** It shows the cost of resilience in storage.

**What it includes.** Replicas across zones and regions. Snapshots and their retention. Backups and immutable copies. Tiers for hot, cool and archive data. Lifecycle rules.

**Why it is needed.** One terabyte of data can become six or more in copies. Each copy has a reason; copies without one should go.

<a id="sec_18_1_4"></a>

### 18.1.4 Managed Service Pricing

**Definition.** Managed service pricing covers the many models by which managed services charge: per instance, per request, per capacity unit or per feature tier.

**Purpose.** It prevents surprises from pricing models that grow with use.

**What it includes.** Per-request charges on gateways, queues and functions. Capacity units on databases. Feature tiers, such as high availability or private endpoints. Per-gigabyte processing on gateways and firewalls. Minimums.

**Why it is needed.** A managed service that is cheap in tests can be expensive at production volumes. Model the cost at peak volumes before choosing.

<a id="sec_18_1_5"></a>

### 18.1.5 Operations as a Cost

**Definition.** Operations as a cost covers the infrastructure spent on running the solution rather than serving users: telemetry, backups, tests and environments.

**Purpose.** It makes hidden operational costs visible.

**What it includes.** Telemetry ingestion and retention (<a href="ch17-performance-capacity-and-observability.md#sec-performance-capacity">Chapter 17</a>). Non-production environments. Load test environments. Backup storage. Security tools charged per resource.

**Why it is needed.** Non-production environments and telemetry often reach a third of a solution’s cost. They follow the same design discipline as production.

**Example.** The order platform’s top three cost drivers in year 2 were cluster nodes, the managed database and data transfer.

> [!WARNING]
>
> ### Common Pitfall
>
> The test environment that never sleeps. A solution keeps four non-production environments at production size, running all year. They cost more than production. Size non-production for its use and stop it when idle.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how non-production environments are run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Smaller, stopped outside working hours | Most solutions | Large savings; start-up time |
> | Created per test, removed after | Mature automation | Lowest cost; automation effort |
> | Production-sized, always on | Performance tests need it, briefly | Realistic; high cost |

*Developed as a case:* [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html).

<a id="sec-unit-costs"></a>

## 18.2 Unit Costs per Request and per Order

Total costs grow with business; unit costs show whether the design is efficient. This section describes how to define and use them. <a href="#fig-18-2">Figure 18.2</a> divides infrastructure cost by a business volume.



<a id="fig-18-2"></a>

![Unit cost: infrastructure cost divided by a business volume](../../assets/diagrams/rendered/ch18-unitcost.png)

*Figure 18.2: Unit cost: infrastructure cost divided by a business volume*



<a id="sec_18_2_1"></a>

### 18.2.1 Unit Costs

**Definition.** A <span data-term="unit-cost">unit cost</span> is a solution’s infrastructure cost divided by a measure of its business work, such as orders or requests.

**Purpose.** It separates growth in business from growth in waste.

**What it includes.** A unit chosen with the business owner. Costs allocated from accounts and tags. Volumes from business systems. Monthly calculation. Trends and targets. The FinOps practice is described in <span data-source="storment-2023-cloud-finops">Cloud FinOps</span>.

**Why it is needed.** A bill that grows 20 % while orders grow 30 % is good news. Only a unit cost shows it.

<a id="sec_18_2_2"></a>

### 18.2.2 Choosing the Unit

**Definition.** Choosing the unit selects the business measure that best reflects a solution’s work.

**Purpose.** It makes unit costs meaningful to owners.

**What it includes.** Orders for the order platform. Store-days for store systems. Contacts for the contact centre. Gigabytes processed for data pipelines. Successful outcomes for AI services (the *Enterprise AI Governance Handbook*).

**Why it is needed.** A unit that the owner recognizes makes cost a business conversation. A unit only engineers understand stays an engineering metric.

<a id="sec_18_2_3"></a>

### 18.2.3 Allocating Costs

**Definition.** Allocating costs assigns cloud charges to solutions, teams and units.

**Purpose.** It makes unit costs and accountability possible.

**What it includes.** Accounts per solution and environment. Tags for shared accounts. Rules for shared costs, such as clusters, networks and platforms. Kubernetes cost allocation by namespace. Standard data formats, such as <span data-source="focus-specification">FOCUS</span>.

**Why it is needed.** Shared clusters and hubs make allocation hard. A rule that is roughly fair and stable is better than a perfect one nobody understands.

<a id="sec_18_2_4"></a>

### 18.2.4 Unit Cost Targets in Design

**Definition.** Unit cost targets in design set the expected cost per unit as a quality attribute.

**Purpose.** They make cost part of design decisions alongside performance and availability.

**What it includes.** A target in the quality attributes (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>). Estimates for each option in design. Checks after go-live. Reviews when unit costs drift.

**Why it is needed.** Without a target, cost is a matter of taste. With one, a design option that doubles the unit cost needs a reason.

<a id="sec_18_2_5"></a>

### 18.2.5 Showing Costs to Teams

**Definition.** Showing costs to teams gives each team regular views of the cost of its own solutions.

**Purpose.** It puts cost information where design decisions are made.

**What it includes.** Dashboards per team and solution. Unit cost trends. Top changes since last month. Recommendations for savings. Showback or chargeback according to enterprise policy (the *Enterprise Cloud Strategy Handbook*).

**Why it is needed.** Teams that never see their costs cannot manage them. Teams that see them weekly often find savings themselves.

**Example.** The order platform’s unit was cost per order. Tagging and account rules allocated about 95 % of its costs; shared hub costs were split by traffic.

> [!WARNING]
>
> ### Common Pitfall
>
> The total cost headline. A monthly report leads with total cloud cost, which rises every month with growth. The board asks for cuts that would hurt revenue. Lead with unit costs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how shared cluster costs are allocated to solutions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By namespace resource requests | Shared clusters with many teams | Fair and actionable; tooling needed |
> | By share of nodes or traffic, estimated | Few teams | Simple; approximate |
> | Not allocated, platform budget | Early stages | No effort; no signal to teams |

*Developed as a case:* [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html).

<a id="sec-transfer-and-network-charges"></a>

## 18.3 Data Transfer and Network Charges

Data movement is often the least understood part of a cloud bill. This section describes where it comes from and how design reduces it. <a href="#fig-18-3">Figure 18.3</a> marks where transfer charges arise.



<a id="fig-18-3"></a>

![Where transfer charges arise in a solution](../../assets/diagrams/rendered/ch18-transfer.png)

*Figure 18.3: Where transfer charges arise in a solution*



<a id="sec_18_3_1"></a>

### 18.3.1 Data Transfer Charges

**Definition.** A <span data-term="data-transfer-charge">data transfer charge</span> is a fee for moving data between zones, regions, providers or the internet.

**Purpose.** They are a cost driver that design decides almost entirely.

**What it includes.** Charges for traffic leaving to the internet. Charges between regions. Charges between zones in some providers. Charges on interconnects and VPNs. Discounts for traffic through CDNs or private connectivity.

**Why it is needed.** Transfer charges grow quietly with data volumes. They often surprise teams because no single resource shows them.

<a id="sec_18_3_2"></a>

### 18.3.2 Processing Charges

**Definition.** Processing charges are fees per gigabyte for traffic passing through managed network components.

**Purpose.** They add cost to every path through NAT gateways, firewalls, transit hubs and endpoints.

**What it includes.** NAT gateway processing. Firewall inspection. Transit hub attachments and data. Private endpoint data. Load balancer capacity units.

**Why it is needed.** Traffic to object storage through a NAT gateway pays processing on every gigabyte. A gateway endpoint for storage can remove that charge.

<a id="sec_18_3_3"></a>

### 18.3.3 Cross-Zone Traffic

**Definition.** Cross-zone traffic is traffic between zones of a region, charged by some providers.

**Purpose.** It balances resilience against cost.

**What it includes.** Service calls spread across zones. Database and broker replication. Consumers reading from other zones’ replicas. Topology-aware routing that prefers the same zone. Minimum instances per zone so that routing stays balanced.

**Why it is needed.** Spreading every call across zones gives resilience and charges. Preferring the same zone keeps resilience and cuts most of the charges.

<a id="sec_18_3_4"></a>

### 18.3.4 Cross-Region and Internet Traffic

**Definition.** Cross-region and internet traffic covers replication, recovery and user traffic leaving a region.

**Purpose.** It is usually the largest transfer charge.

**What it includes.** Replication to the recovery region. Analytics copies to another region or provider. Content served to users, ideally through a CDN. API responses to partners. Compression and deduplication.

**Why it is needed.** A CDN reduces internet transfer charges as well as latency. Compression reduces every transfer charge at the price of some CPU.

<a id="sec_18_3_5"></a>

### 18.3.5 Showing Data Paths in Designs

**Definition.** Showing data paths in designs marks the main data flows with their volumes and the charges they cause.

**Purpose.** It lets reviewers see transfer costs before they appear on the bill.

**What it includes.** Flows between zones, regions, providers and the internet. Volumes per day. Components with processing charges on the path. Estimated monthly cost per flow. Alternatives considered.

**Why it is needed.** A network view without volumes hides the cost. Adding volumes to the main flows makes transfer costs part of the review.

**Example.** In year 2, the order platform and data platform paid about EUR 41,000 a month in transfer and processing charges.

> [!WARNING]
>
> ### Common Pitfall
>
> Storage through the NAT gateway. A data pipeline reads terabytes from object storage in its own region through a NAT gateway. Processing charges exceed the storage cost. Use private or gateway endpoints for storage.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how services prefer zones for internal calls.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Topology-aware routing with balanced instances per zone | Cross-zone charges matter | Lower charges; minimum instances per zone |
> | Even spreading across zones | Small volumes | Simple; charges grow with volume |
> | Single zone for chatty components | Low tiers only | Lowest charges; zone failure risk |

*Developed as a case:* [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html).

<a id="sec-rightsizing-and-commitments"></a>

## 18.4 Rightsizing and Commitments in Design

Resources are often larger than needed, and steady use is often paid at full price. This section describes how design addresses both. <a href="#fig-18-4">Figure 18.4</a> puts rightsizing before commitments for the stable base.



<a id="fig-18-4"></a>

![Rightsizing first, then commitments for the stable base](../../assets/diagrams/rendered/ch18-commit.png)

*Figure 18.4: Rightsizing first, then commitments for the stable base*



<a id="sec_18_4_1"></a>

### 18.4.1 Rightsizing

**Definition.** <span data-term="rightsizing">Rightsizing</span> adjusts the size and type of resources to match their measured use.

**Purpose.** It removes paid capacity that nobody uses.

**What it includes.** Utilization data over weeks, including peaks. Instance type and size changes. Kubernetes requests and limits tuned from use. Database tiers matched to load. Storage tiers and volumes reduced. Recommendations from provider tools.

**Why it is needed.** Initial sizes are guesses made before the solution runs. Rightsizing after a few weeks of real use often saves a quarter or more of compute.

<a id="sec_18_4_2"></a>

### 18.4.2 Requests and Limits in Clusters

**Definition.** Requests and limits in clusters are the settings that reserve and cap resources for each container.

**Purpose.** They decide how many nodes a cluster needs.

**What it includes.** Requests set from measured use plus margin. Limits to prevent runaway use. Vertical autoscaling recommendations. Reviews of namespaces with large unused requests. Quotas per namespace.

**Why it is needed.** Containers request what developers guess. Clusters buy nodes for the requests, not the use, so inflated requests waste nodes.

<a id="sec_18_4_3"></a>

### 18.4.3 Commitments in Design

**Definition.** Commitments in design use reserved capacity, savings plans or spend commitments for a solution’s stable baseline.

**Purpose.** They lower the price of predictable use.

**What it includes.** Baseline load from history. Commitment types that allow flexibility between instance types and services. Coverage targets, such as 70 % to 80 % of the baseline. The enterprise’s overall <span data-term="cloud-commitment">cloud commitment</span> (the *Enterprise Cloud Strategy Handbook*, <a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a> (Business Cases, Contracts and Licensing)).

**Why it is needed.** Committing before rightsizing locks in waste. Rightsize first, then commit to what remains stable.

<a id="sec_18_4_4"></a>

### 18.4.4 Spot and Interruptible Capacity

**Definition.** Spot and interruptible capacity is spare provider capacity sold at a discount that can be reclaimed at short notice.

**Purpose.** It lowers the cost of work that tolerates interruption.

**What it includes.** Batch jobs, tests and stateless workers. Node pools of interruptible instances in clusters. Handling of interruption notices. Fallback to on-demand capacity. Diversity of instance types.

**Why it is needed.** Interruptible capacity suits work that can stop and restart. It does not suit databases or the last instances of a service.

<a id="sec_18_4_5"></a>

### 18.4.5 Scheduling and Scale to Zero

**Definition.** Scheduling and scale to zero stop resources when they are not needed.

**Purpose.** They remove cost for idle time.

**What it includes.** Schedules for non-production environments. Scale to zero for serverless and event-driven services. Batch clusters created per run. Policies that find idle resources.

**Why it is needed.** An environment used 50 hours a week but running 168 hours wastes two thirds of its cost.

<a id="tbl-18-1"></a>



Table 18.1: Market examples of cost allocation and cost tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Provider cost tools | <span data-product="aws-cost-explorer">AWS Cost Explorer</span>, <span data-product="microsoft-cost-management">Microsoft Cost Management</span>, <span data-product="google-cloud-billing">Google Cloud Billing reports</span> | Allocation, recommendations and export formats differ |
| Kubernetes cost allocation | <span data-product="kubecost">Kubecost</span>, <span data-product="opencost">OpenCost</span> | Allocation model, multi-cluster support and editions differ |
| Cost in pipelines | <span data-product="infracost">Infracost</span> | Supported infrastructure code tools and policy features differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** After three months of production, the order platform reduced container requests by about 30 % from measured use. The cluster needed 11 fewer nodes outside peak season.

> [!WARNING]
>
> ### Common Pitfall
>
> Commit, then shrink. A team buys three-year reserved capacity for its launch sizes. Rightsizing three months later halves the need, and the reservations go unused. Rightsize before committing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much of a solution’s baseline is covered by commitments.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | 70 % to 80 % of the stable baseline | Most solutions after rightsizing | Lower price; some on-demand flexibility |
> | Close to 100 % | Very stable, long-lived solutions | Lowest price; risk if use falls |
> | None | New or changing solutions | Full flexibility; full price |

<a id="sec-cost-fitness-function"></a>

## 18.5 Cost as a Fitness Function

Cost can be checked automatically like other quality attributes. This section describes how. <a href="#fig-18-5">Figure 18.5</a> places the estimate, guardrail and review in the delivery path.



<a id="fig-18-5"></a>

![Cost checks in the delivery path: estimate, guardrail, review](../../assets/diagrams/rendered/ch18-costcheck.png)

*Figure 18.5: Cost checks in the delivery path: estimate, guardrail, review*



<a id="sec_18_5_1"></a>

### 18.5.1 Cost Estimates in Pipelines

**Definition.** Cost estimates in pipelines calculate the cost change of an infrastructure change before it is applied.

**Purpose.** They show cost at the moment of decision.

**What it includes.** Tools that read infrastructure code and price changes. Comments on pull requests with monthly cost changes. Thresholds that require approval. History of estimates against actual costs.

**Why it is needed.** An engineer who sees that a change adds EUR 3,000 a month can choose differently before merging. After deployment, the change is harder to undo.

<a id="sec_18_5_2"></a>

### 18.5.2 Cost Guardrails

**Definition.** Cost guardrails are policies that block or warn about changes with cost risks.

**Purpose.** They prevent common expensive mistakes.

**What it includes.** Required tags for allocation. Limits on instance sizes and types per environment. Approved regions. Rules against public IP sprawl or unattached volumes. Policies as code (the *Infrastructure Engineering Handbook*).

**Why it is needed.** Guardrails catch the expensive mistakes that reviews miss, such as an oversized test database or a GPU instance left running.

<a id="sec_18_5_3"></a>

### 18.5.3 Anomaly Detection

**Definition.** Cost anomaly detection finds unexpected changes in spending soon after they start.

**Purpose.** It limits the damage from mistakes and attacks.

**What it includes.** Daily comparisons with expected cost. Alerts to owners. Detection per account, service and tag. Investigation steps. Links to change history.

**Why it is needed.** A misconfigured job or a compromised account can cost thousands per day. Detection within a day limits it.

<a id="sec_18_5_4"></a>

### 18.5.4 Cost in Architecture Reviews

**Definition.** Cost in architecture reviews makes unit cost and cost drivers part of design and periodic reviews.

**Purpose.** It keeps cost a design attribute over the solution’s life.

**What it includes.** Cost drivers and unit cost targets in design documents. Estimates per option. Yearly reviews of unit cost trends. Fitness functions for cost (<a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>). Decisions recorded when cost targets change.

**Why it is needed.** Reviews that check availability and security but not cost leave cost to the finance team, which cannot change designs.

<a id="sec_18_5_5"></a>

### 18.5.5 Sustainability and Cost

**Definition.** Sustainability and cost recognizes that many cost reductions also reduce energy and emissions.

**Purpose.** It aligns two goals that usually point the same way.

**What it includes.** Rightsizing and scale to zero. Efficient instance types. Data lifecycle and fewer copies. Region choices with lower carbon intensity where allowed. Reports from provider carbon tools (<a href="ch23-evolving-cloud-solutions.md#sec-evolving-solutions">Chapter 23</a>).

**Why it is needed.** Idle resources waste money and energy alike. Removing them serves both goals.

**Example.** From year 2, pull requests to the order platform’s infrastructure showed cost estimates. Changes adding more than EUR 2,000 a month needed the solution architect’s approval.

> [!WARNING]
>
> ### Common Pitfall
>
> The anomaly found at month end. A test of a new data job runs in a loop over a weekend and costs EUR 18,000. Finance finds it in the monthly bill three weeks later. Detect anomalies daily.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens when a change raises a solution’s cost above a threshold.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Approval by the solution architect | Most solutions | Conscious decisions; small delay |
> | Warning only | Low-cost solutions | No friction; weaker control |
> | Block until budget is raised | Strict budgets | Strong control; slows delivery |

*Developed as a case:* [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html).

<a id="sec-halved-transfer-charges"></a>

## 18.6 Worked Example — A Design That Halved Transfer Charges

**Context and constraints.** In year 2 the order platform and the data platform paid about EUR 41,000 a month in data transfer and processing charges. Its order platform share was the platform’s third-largest cost. Nobody could say which flows caused it.

**Approach.** The architect added volumes and charges to the main data flows in the network view.

<a id="tbl-18-2"></a>



Table 18.2: Network charges of the retailer’s main data flows

| Flow | Monthly charges before | Change |
|:---|:---|:---|
| Data platform reading order archives through NAT | About EUR 14,000 | Gateway endpoint for object storage |
| Event broker replication and consumers across zones | About EUR 11,000 | Consumers read from replicas in their own zone |
| Service calls across zones | About EUR 7,000 | Same-zone routing preference, balanced instances per zone |
| Replication to the second region | About EUR 6,000 | Compression enabled; unchanged otherwise |
| Other | About EUR 3,000 | No change |



**Decisions.** The three largest flows changed first. Recovery replication stayed as it was, apart from compression. <a href="#fig-18-6">Figure 18.6</a> ranks the transfer charges by flow and names the change made to each.



<a id="fig-18-6"></a>

![Transfer and processing charges by flow before the redesign, in thousands of euros a month, with the change made to each flow](../../assets/diagrams/rendered/ch18-transfercase.png)

*Figure 18.6: Transfer and processing charges by flow before the redesign, in thousands of euros a month, with the change made to each flow*



**Failure scenario.** Two weeks after same-zone routing was enabled, one zone had fewer pods of the inventory service after a node replacement. Same-zone preference (PreferClose) kept sending that zone’s traffic to its own pods, which overloaded. Inventory latency in that zone rose to three seconds for 20 minutes.

**Outcome.** The service gained a minimum number of pods per zone. It moved to proportional topology-aware routing, which falls back to all zones when instances are unbalanced. Transfer and processing charges fell to about EUR 19,000 a month. The flow volumes became part of the network view, and a fitness function warned on new storage traffic through NAT.

> [!NOTE]
>
> ### Review Checklist — Cost-Aware Infrastructure Design
>
> - □ Each design names its top cost drivers and a unit cost target.
> - □ Costs are allocated to solutions, and teams see their own costs regularly.
> - □ Main data flows show volumes and the charges they cause.
> - □ Storage traffic uses private or gateway endpoints, not NAT.
> - □ Internal calls prefer the same zone, with balance and fallback.
> - □ Resources are rightsized from measured use before commitments are bought.
> - □ Cost estimates appear in pull requests, with thresholds for approval.
> - □ Cost anomalies are detected daily.

*Developed as a case:* [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html).

<a id="sec_18_7"></a>

## 18.7 Chapter Review

<a id="sec_18_7_1"></a>

### 18.7.1 Key Takeaways

- Design choices set most of a solution’s cost; the top drivers deserve design attention.
- Unit costs, such as cost per order, separate business growth from waste.
- Transfer and processing charges come from data paths, which designs can change.
- Rightsize first, then commit to the stable baseline.
- Cost estimates, guardrails and anomaly detection make cost a fitness function.

<a id="sec_18_7_2"></a>

### 18.7.2 Review Questions

1.  What does one unit of work cost in your most important solution?
2.  Which data flows cause your transfer charges?
3.  How much of your container requests is unused?
4.  What share of your commitments was used last month?
5.  How long would it take to notice a runaway cost?

<a id="sec_18_8"></a>

## 18.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy): cloud economics at enterprise level.
- *Solutions Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_ch_18) (Architecture Evolution and Economics): economics in solution decisions.
- <span data-source="storment-2023-cloud-finops">Cloud FinOps</span>: cloud financial management practice.
- <span data-source="finops-framework">FinOps Framework</span>: capabilities and practices of FinOps.

---

← [17. Performance, Capacity and Observability](ch17-performance-capacity-and-observability.md) · [Contents](../../README.md) · [19. Identity, Access and Security by Design](ch19-identity-access-and-security.md) →
