← [22. Documenting Infrastructure Architecture](ch22-documenting-infrastructure.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-evolving-solutions"></a>

# 23. Evolving Cloud Solutions

A cloud solution is never finished. Providers release and retire services, loads change, costs and carbon targets tighten, and parts of the design age. This chapter describes how solutions evolve: modernizing in place, retiring infrastructure and designing for sustainability. It covers adopting new services safely and architecture reviews over time. It closes with the retirement of the last virtual machines of the retailer’s web shop, and with what the book’s chapters add up to.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution that was modern at launch now carries old components, manual steps and rising costs.
> - A provider announces the retirement of a service or version the solution uses.
> - Old infrastructure keeps running because nobody is sure what depends on it.
> - Sustainability targets reach the solution’s design.
> - Teams want to adopt a new service and nobody knows how to try it safely.

> [!TIP]
>
> ### Key Takeaway
>
> Solutions evolve in small, continuous steps guided by periodic reviews against their quality targets. Retirement is planned as carefully as creation: dependencies found, partners told, systems made read-only, then removed. Sustainability is a design attribute measured per unit of work. New services enter through trials with exit criteria. Every review produces decisions, recorded and followed.

<a id="sec-modernizing-in-place"></a>

## 23.1 Modernizing in Place

Most solutions improve while they run. This section describes how to modernize without stopping. <a href="#fig-23-1">Figure 23.1</a> shows a running solution modernized in small steps.



<a id="fig-23-1"></a>

![Modernizing in place: small steps on a running solution](../../assets/diagrams/rendered/ch23-modern.png)

*Figure 23.1: Modernizing in place: small steps on a running solution*



<a id="sec_23_1_1"></a>

### 23.1.1 Modernizing in Place

**Definition.** Modernizing in place improves a running solution step by step, without a big rewrite or migration.

**Purpose.** It keeps solutions current at low risk.

**What it includes.** Replacing components one at a time. Moving from virtual machines to containers or managed services. Upgrading versions on a schedule. Removing manual steps. Using traffic splitting and flags for each change (<a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>).

**Why it is needed.** Big rewrites take years and often fail. Steady improvements keep a solution modern without betting it on one project.

<a id="sec_23_1_2"></a>

### 23.1.2 Version Currency

**Definition.** Version currency keeps operating systems, runtimes, databases and cluster versions within supported windows.

**Purpose.** It avoids forced upgrades under deadline and unpatched vulnerabilities.

**What it includes.** Inventories of versions per solution. Support windows from providers and projects. Upgrade calendars. Automated upgrades where safe. Standards that set supported versions (the *Enterprise Cloud Strategy Handbook*, <a href="ch20-migrating-workloads.md#sec-workload-migration">Chapter 20</a> (Infrastructure Standards and Lifecycle)).

**Why it is needed.** Managed Kubernetes versions leave support every year or so. A solution that upgrades on a calendar never faces an emergency upgrade.

<a id="sec_23_1_3"></a>

### 23.1.3 Strangling Old Components

**Definition.** Strangling old components replaces parts of an old system gradually, routing traffic to new parts until the old one can be removed.

**Purpose.** It replaces components that cannot be changed in place.

**What it includes.** A routing layer in front of the old component. New implementations for one function at a time. Traffic moved function by function. The old component retired when it serves nothing.

**Why it is needed.** The pattern works for infrastructure as well as code: an old load balancer, file server or batch host can be strangled function by function.

<a id="sec_23_1_4"></a>

### 23.1.4 Paying Down Infrastructure Debt

**Definition.** Paying down infrastructure debt removes the shortcuts and workarounds that accumulate in running solutions.

**Purpose.** It keeps operating effort and risk from growing.

**What it includes.** A register of infrastructure debt: manual steps, exceptions, old patterns. Estimates of effort and risk. A share of each team’s capacity for debt. Debt tied to review findings.

**Why it is needed.** Debt left alone grows interest: more incidents, more manual work, slower changes. A steady share of capacity keeps it under control.

<a id="sec_23_1_5"></a>

### 23.1.5 Measuring Modernization

**Definition.** Measuring modernization tracks whether a solution is getting more current, efficient and reliable.

**Purpose.** It shows progress and where to focus.

**What it includes.** Share of components on supported versions. Manual steps remaining. Unit cost and carbon per unit. Incidents and recovery times. Debt items open and closed.

**Why it is needed.** Without measures, modernization becomes a list of good intentions. With them, it becomes a trend that teams can see.

**Example.** Between years 1 and 3, the order platform moved search from virtual machines to a managed service and retired its last virtual machines. From year 2 it upgraded its cluster version three times a year without an emergency.

> [!WARNING]
>
> ### Common Pitfall
>
> The rewrite that never shipped. A team stops improving its solution to build a new version from scratch. Two years later the new version is unfinished and the old one is three versions behind. Improve in place unless a rewrite has a clear, short path.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a solution keeps its cluster versions current.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Scheduled upgrades every release cycle, tested in staging | Most solutions | No emergencies; regular effort |
> | Upgrades when support ends | Low change capacity | Less frequent; deadline pressure |
> | Provider automatic upgrades | Simple workloads with good tests | Least effort; less control over timing |

<a id="sec-retiring-infrastructure"></a>

## 23.2 Retiring Infrastructure

Retirement removes cost, risk and work. This section describes how to retire infrastructure safely. <a href="#fig-23-2">Figure 23.2</a> sets out the stages of retirement, from finding users to removal.



<a id="fig-23-2"></a>

![Retirement in stages: find users, tell them, make read-only, stop, remove](../../assets/diagrams/rendered/ch23-retire.png)

*Figure 23.2: Retirement in stages: find users, tell them, make read-only, stop, remove*



<a id="sec_23_2_1"></a>

### 23.2.1 Decommissioning

**Definition.** <span data-term="decommissioning">Decommissioning</span> is the planned removal of infrastructure, including its data, addresses, rules, records and contracts.

**Purpose.** It ends cost and risk that old infrastructure carries.

**What it includes.** Dependency discovery. Notices to users and partners. Data archived or deleted according to retention rules. Resources removed. DNS records, firewall rules, routes and certificates removed. Licences and contracts ended.

**Why it is needed.** Infrastructure left running after its purpose costs money, needs patching and offers attackers a forgotten door.

<a id="sec_23_2_2"></a>

### 23.2.2 Finding Dependents

**Definition.** Finding dependents identifies every system, person and partner that still uses infrastructure planned for retirement.

**Purpose.** It prevents retirements that break unknown users.

**What it includes.** Flow logs over at least a month, longer for quarterly jobs. Access logs. Partner contracts and allow lists. Inventories and configuration searches. Interviews with operations.

**Why it is needed.** The retailer’s migrations showed that documents miss callers (<a href="ch20-migrating-workloads.md#sec-workload-migration">Chapter 20</a>). Retirement needs the same flow evidence.

<a id="sec_23_2_3"></a>

### 23.2.3 Retiring in Stages

**Definition.** Retiring in stages moves infrastructure through read-only, stopped and removed states, with time between each.

**Purpose.** It makes mistakes recoverable.

**What it includes.** Read-only or scaled to zero first. Stopped with backups after a waiting period. Removed after a further period. Each stage announced. Fast restore while backups exist.

**Why it is needed.** Stopping a system makes forgotten dependents fail loudly. Removing it at once makes them fail with no way back.

<a id="sec_23_2_4"></a>

### 23.2.4 Partners and External Dependents

**Definition.** Partners and external dependents are organizations outside the enterprise that depend on infrastructure being retired.

**Purpose.** They need more notice and coordination than internal users.

**What it includes.** Lists of partners per system. Notices weeks in advance. Changes to addresses, certificates or protocols communicated. Test windows with partners. Contacts during the switch.

**Why it is needed.** Partners have their own change cycles. An address change that takes minutes internally can take weeks to reach a partner’s firewall.

<a id="sec_23_2_5"></a>

### 23.2.5 Clean-Up after Retirement

**Definition.** Clean-up after retirement removes the traces that retired systems leave across shared infrastructure.

**Purpose.** It closes paths and keeps inventories accurate.

**What it includes.** DNS records and certificates. Firewall rules and routes. Identity roles and service accounts. Monitoring and alerts. Inventory and diagram entries (<a href="ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a>). Cost allocation tags.

**Why it is needed.** Old DNS records can point to addresses later reused by others. Stale rules leave paths open. Clean-up is part of the retirement, not an extra.

**Example.** When the data centre exit finished, the retailer removed about 1,300 servers, storage arrays and network devices. About 30 % were resold, 10 % kept as spares and the rest recycled (the *Enterprise Cloud Strategy Handbook*, <a href="ch21-multi-cloud-and-portable.md#sec-portable-solutions">Chapter 21</a> (Sustainable Infrastructure)).

> [!WARNING]
>
> ### Common Pitfall
>
> The dangling record. A retired service’s DNS record still points to a cloud address that was released. Someone else obtains the address and serves content under the enterprise’s name. Remove records when resources go.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how long a retired system’s backups are kept after removal.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | According to data retention rules, then deleted | Most systems | Lawful and tidy; rules to apply |
> | Indefinitely, just in case | Never by default | Feels safe; cost and privacy risk |
> | Deleted at removal | Systems with no retained data | Clean; no way back |

<a id="sec-sustainability-in-design"></a>

## 23.3 Sustainability in the Design

Infrastructure uses energy and materials. This section describes how solution designs reduce their footprint. <a href="#fig-23-3">Figure 23.3</a> shows the sustainability levers in a solution design.



<a id="fig-23-3"></a>

![Sustainability levers in a solution design](../../assets/diagrams/rendered/ch23-sustain.png)

*Figure 23.3: Sustainability levers in a solution design*



<a id="sec_23_3_1"></a>

### 23.3.1 Emissions of a Solution

**Definition.** Emissions of a solution are the greenhouse gas emissions caused by the infrastructure it uses, from energy and from manufacturing hardware.

**Purpose.** They make the solution’s environmental impact measurable.

**What it includes.** Energy of compute, storage and network. Grid carbon intensity of each region. Embodied emissions of hardware. Provider carbon reports. Accounting principles from the <span data-source="ghg-protocol-corporate-standard">GHG Protocol</span>.

**Why it is needed.** What is measured can be reduced. Provider reports give a starting point; per-solution estimates give a target.

<a id="sec_23_3_2"></a>

### 23.3.2 Carbon per Unit of Work

**Definition.** <span data-term="software-carbon-intensity">Software carbon intensity</span> expresses emissions per unit of work, such as per order or per request.

**Purpose.** It separates efficiency from growth, as unit cost does.

**What it includes.** Energy and embodied emissions allocated to the solution. A functional unit, such as one order. Calculation as defined in <span data-source="iso-iec-21031">ISO/IEC 21031:2024</span>. Trends and targets.

**Why it is needed.** The retailer’s target was to halve technology emissions per online order within four years. The *Enterprise Cloud Strategy Handbook*, <a href="ch21-multi-cloud-and-portable.md#sec-portable-solutions">Chapter 21</a> (Sustainable Infrastructure), sets it. Solutions turned it into their own unit targets.

<a id="sec_23_3_3"></a>

### 23.3.3 Using Less

**Definition.** Using less reduces the resources a solution consumes for the same work.

**Purpose.** It is the largest and cheapest sustainability lever.

**What it includes.** Rightsizing (<a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a>). Scale to zero for idle services. Fewer copies of data. Lifecycle rules for storage. Efficient code paths for the busiest functions.

**Why it is needed.** Most reductions in cost are also reductions in emissions. Teams that manage cost well already do much for sustainability.

<a id="sec_23_3_4"></a>

### 23.3.4 Where and When to Run

**Definition.** Where and when to run chooses regions and times with lower carbon intensity for work that can move.

**Purpose.** It reduces emissions for flexible workloads.

**What it includes.** Regions with lower grid intensity, within permitted locations. Batch work scheduled when grids are cleaner. Carbon data from providers and grid operators. Limits from latency and residency.

**Why it is needed.** The retailer moved its nightly analytics batch to the second EU region, where grid intensity was about 40 % lower.

<a id="sec_23_3_5"></a>

### 23.3.5 Efficient Platforms and Models

**Definition.** Efficient platforms and models choose instance types, accelerators and AI models that do the work with less energy.

**Purpose.** They reduce the footprint of compute-heavy workloads.

**What it includes.** Newer, more efficient instance families. Processor architectures with better performance per watt. Right-sized AI models for each task. Batching and caching of model calls.

**Why it is needed.** In year 3, AI added about 6 % to the retailer’s technology footprint. Part of it came from using the largest model for simple classification. Model size guidance followed.

<a id="tbl-23-1"></a>



Table 23.1: Market examples of carbon reporting and measurement tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Provider carbon reports | <span data-product="aws-customer-carbon-footprint-tool">AWS Customer Carbon Footprint Tool</span>, <span data-product="azure-carbon-optimization">Azure carbon optimization</span>, <span data-product="google-cloud-carbon-footprint">Google Cloud Carbon Footprint</span> | Scope coverage, granularity and methods differ |
| Open measurement tools | <span data-product="cloud-carbon-footprint">Cloud Carbon Footprint</span>, <span data-product="kepler">Kepler</span> | Estimation method, level (account or pod) and maintenance differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The order platform reported carbon per order alongside cost per order from year 2, using provider reports and its own allocation.

> [!WARNING]
>
> ### Common Pitfall
>
> Sustainability as a report only. An enterprise publishes a yearly emissions figure, but no solution has a target or a measure. Nothing in the designs changes. Give solutions unit targets.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a flexible batch workload chooses where to run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The permitted region with lowest carbon intensity | Latency and residency allow | Lower emissions; data movement |
> | The region of its data | Large data volumes | Less transfer; higher intensity possibly |
> | Cheapest region | Cost is the only driver | Lowest cost; ignores emissions |

<a id="sec-adopting-new-services"></a>

## 23.4 Adopting New Services Safely

Providers release new services constantly. This section describes how solutions adopt them without unmanaged risk. <a href="#fig-23-4">Figure 23.4</a> follows a new service from assessment and trial to standard or stop.



<a id="fig-23-4"></a>

![Adopting a new service: assess, trial with exit criteria, standardize or stop](../../assets/diagrams/rendered/ch23-adopt.png)

*Figure 23.4: Adopting a new service: assess, trial with exit criteria, standardize or stop*



<a id="sec_23_4_1"></a>

### 23.4.1 Assessing New Services

**Definition.** Assessing new services checks a service against the enterprise’s standards and risks before use.

**Purpose.** It prevents adoption of services that cannot meet requirements.

**What it includes.** Regions and zones available. Security features: private endpoints, encryption, identity. Compliance and data residency. Maturity: preview or generally available. Pricing model at expected volumes. Exit options.

**Why it is needed.** A service in preview may change or disappear. A service without private endpoints may break the private-by-default design.

<a id="sec_23_4_2"></a>

### 23.4.2 Trials with Exit Criteria

**Definition.** Trials with exit criteria test a new service in a limited scope with defined conditions for success and for stopping.

**Purpose.** They turn adoption into a reversible experiment.

**What it includes.** A sandbox account or a non-critical workload. Success criteria: performance, cost, operability. Stop criteria. A time limit. A decision at the end, recorded.

**Why it is needed.** Without exit criteria, trials drift into production by default. With them, stopping is a normal result.

<a id="sec_23_4_3"></a>

### 23.4.3 Standardizing Adopted Services

**Definition.** Standardizing adopted services makes a successful service available to all teams through modules, guardrails and reference designs.

**Purpose.** It spreads a good choice with the controls it needs.

**What it includes.** Infrastructure modules with secure defaults. Guardrails for the service. Updates to reference designs (<a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>). Documentation and support. Entry in the technology standards.

**Why it is needed.** A service adopted by one team in its own way becomes ten ways when others follow. Standardizing early gives one way.

<a id="sec_23_4_4"></a>

### 23.4.4 Provider Retirements

**Definition.** Provider retirements are announcements that a service, feature or version will stop.

**Purpose.** They force changes on solutions with deadlines set by others.

**What it includes.** Monitoring of provider announcements. Inventories that show which solutions use what. Plans with owners and dates. Contract terms on notice periods (the *Enterprise Cloud Strategy Handbook*, <a href="ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a> (Sourcing Models and Provider Selection)).

**Why it is needed.** Retirements announced with twelve months’ notice still surprise teams that do not watch. An inventory turns an announcement into a list of affected solutions.

<a id="sec_23_4_5"></a>

### 23.4.5 New Services for Agents and AI

**Definition.** New services for agents and AI are the fast-changing offerings for model hosting, agent runtimes and sandboxes (<a href="ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a>).

**Purpose.** They need the same discipline as other services, applied faster.

**What it includes.** Trials with narrow scopes. Security reviews of agent permissions. Cost checks at expected volumes. Exit options, given how quickly the market changes. Reference designs updated as patterns settle.

**Why it is needed.** AI services change monthly. Trials with short time limits and clear exits keep adoption fast and reversible.

**Example.** In year 3, the retailer trialled a managed agent runtime for six weeks with exit criteria on cost and isolation. It was standardized with a module and two guardrails.

> [!WARNING]
>
> ### Common Pitfall
>
> The preview in production. A team builds a production feature on a service in preview. The provider changes its interface twice and then retires it. Use preview services only in trials.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when a new provider service may be used in production.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | After a trial with criteria met and a module published | Most services | Controlled adoption; some delay |
> | When generally available, at the team’s discretion | Low-risk services | Fast; uneven controls |
> | At once, including previews | Never for tier 1 | Fastest; change and retirement risk |

<a id="sec-reviews-over-time"></a>

## 23.5 Architecture Reviews over Time

Solutions need periodic reviews after their first design review. This section describes how to run them. <a href="#fig-23-5">Figure 23.5</a> shows the periodic and triggered reviews and how many of their findings were closed.



<a id="fig-23-5"></a>

![Periodic and triggered reviews over a solution’s life, and the findings they tracked](../../assets/diagrams/rendered/ch23-reviews.png)

*Figure 23.5: Periodic and triggered reviews over a solution’s life, and the findings they tracked*



<a id="sec_23_5_1"></a>

### 23.5.1 Periodic Reviews

**Definition.** Periodic reviews examine a running solution against its quality targets, standards and current options at set intervals.

**Purpose.** They catch drift and missed opportunities.

**What it includes.** Yearly reviews for tier 1 solutions. Inputs: targets and measurements, incidents, costs, debt, provider changes. Reviewers from architecture, security, operations and finance. Findings with owners and dates. Well-architected reviews as a structure (<a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>).

**Why it is needed.** A solution reviewed only at design drifts for years. A yearly review keeps it aligned with targets that themselves change.

<a id="sec_23_5_2"></a>

### 23.5.2 Triggered Reviews

**Definition.** Triggered reviews happen after events that may change the design: major incidents, large changes in load, new regulations or provider retirements.

**Purpose.** They bring architecture into decisions when they matter.

**What it includes.** Triggers listed in the governance process. Short reviews focused on the trigger. Decisions recorded. Follow-up in the next periodic review.

**Why it is needed.** The retailer’s regional outage in year 3 triggered reviews of offline design and failover triggers. Waiting for the yearly review would have left the gaps open through peak season.

<a id="sec_23_5_3"></a>

### 23.5.3 Fitness Functions over Time

**Definition.** Fitness functions over time track measures of architecture qualities continuously between reviews.

**Purpose.** They show drift as it happens.

**What it includes.** Automated checks of cost, performance, security and structure (<a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>). Trends reviewed monthly. New functions added after incidents. Retired functions when no longer relevant.

**Why it is needed.** A fitness function on storage traffic through NAT (<a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a>) catches in a day what a review catches in a year.

<a id="sec_23_5_4"></a>

### 23.5.4 Following Up Findings

**Definition.** Following up findings tracks review findings to closure.

**Purpose.** It makes reviews change solutions.

**What it includes.** Findings in the team’s backlog. Owners and dates. Status reported to architecture governance. Escalation when high findings are overdue. Review of closure at the next review.

**Why it is needed.** Reviews that produce reports and no changes lose credibility. Tracked findings turn advice into improvement.

<a id="sec_23_5_5"></a>

### 23.5.5 Learning across Solutions

**Definition.** Learning across solutions shares findings from one solution’s reviews with all others.

**Purpose.** It fixes the same problem everywhere at once.

**What it includes.** Common findings summarized each quarter. Updates to reference designs, modules and guardrails. Communities of practice. Pitfall lists.

**Why it is needed.** The missing restore tests found in nine reviews in year 2 led to one change in the database module (<a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>). One fix reached every solution.

**Example.** By year 3, the order platform had had two periodic reviews and three triggered reviews. 41 of 44 high and medium findings were closed.

> [!WARNING]
>
> ### Common Pitfall
>
> Reviews as audits. Teams prepare for reviews as for an exam, hiding problems and arguing findings. Reviews find little and change nothing. Run reviews as joint problem solving with tracked actions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how often tier 1 solutions are reviewed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Yearly, plus triggered reviews | Most tier 1 solutions | Current and responsive; review effort |
> | Every two years, plus triggered reviews | Stable solutions with strong fitness functions | Less effort; slower to catch drift |
> | Only when triggered | Lower tiers | Least effort; drift between events |

<a id="sec-retiring-last-vms"></a>

## 23.6 Worked Example — Retiring the Last Virtual Machines of the Web Shop

**Context and constraints.** In year 3 the order platform still ran four virtual machines. Two generated invoice documents with a commercial library licensed per server. Two ran a file transfer server for carriers, which collected shipping manifests every night. The machines needed monthly patching, and the file transfer server had been an exception to the private-by-default design.

**Approach.** The architect planned the retirement in stages.

<a id="tbl-23-2"></a>



Table 23.2: Stages of retiring the web shop’s last virtual machines

| Component | Replacement | Stage plan |
|:---|:---|:---|
| Invoice generation | Container service with an open-source document library | Parallel run for one month, then switch |
| File transfer for carriers | Managed file transfer service | Partners told six weeks before; switch per carrier |
| Virtual machines | None | Read-only for two weeks, stopped for two, then removed |



**Decisions.** Invoices from both paths were compared for a month. Carriers moved one by one. <a href="#fig-23-6">Figure 23.6</a> follows the last virtual machines to retirement and the address allow-list problem.



<a id="fig-23-6"></a>

![Retiring the last virtual machines. Dashed arrows: the address allow-list problem and its fix](../../assets/diagrams/rendered/ch23-lastvms.png)

*Figure 23.6: Retiring the last virtual machines. Dashed arrows: the address allow-list problem and its fix*



**Failure scenario.** After the switch, one carrier’s nightly manifests failed for a day. Its firewall allowed connections only to the old server’s address, and the notice had not mentioned the new addresses. Deliveries in two countries were planned by hand that morning.

**Outcome.** The carrier added the new addresses the same day. The partner checklist gained a step: new addresses, certificates and protocols sent with every notice and confirmed by each partner. The last virtual machines were removed in month 34. Monthly patching ended for the platform, licence and machine costs fell by about EUR 2,300 a month, and the file transfer exception closed.

> [!NOTE]
>
> ### Review Checklist — Evolving Cloud Solutions
>
> - □ Solutions modernize in small steps measured against their quality targets.
> - □ Versions are upgraded on a calendar, within support windows.
> - □ Infrastructure debt has a register and a share of team capacity.
> - □ Retirement follows stages: find dependents, notify, read-only, stop, remove, clean up.
> - □ Partners receive new addresses, certificates and protocols with every notice.
> - □ Solutions have carbon per unit targets alongside unit costs.
> - □ New services enter through trials with exit criteria, then modules and guardrails.
> - □ Tier 1 solutions have yearly and triggered reviews, with findings tracked to closure.

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- Modernize in place, in small steps, rather than waiting for a rewrite.
- Retire infrastructure in stages, with flow evidence and partner notice, and clean up its traces.
- Sustainability is a design attribute measured per unit of work, and most of it comes from using less.
- Adopt new services through trials with exit criteria, then standardize them.
- Periodic and triggered reviews, fitness functions and tracked findings keep solutions aligned over time.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  Which components of your solutions are oldest, and what would replace them?
2.  What infrastructure is still running that nobody uses?
3.  What is the carbon per unit of work of your most important solution?
4.  How do new provider services enter your production solutions?
5.  How many findings from your last architecture review are still open?

**From strategy to solutions to engineering.** This book has followed solutions from requirements to retirement. Its chapters turn the enterprise choices of the *Enterprise Cloud Strategy Handbook* into designs: compute, storage, networks, traffic, availability, recovery, cost, security, migration and evolution. The *Infrastructure Engineering Handbook* continues the descent into code, clusters and network operations. The retailer’s order platform appeared in most chapters: designed in year 1, tested and corrected in year 2, and proved under load and failure in year 3.

<a id="sec_23_8"></a>

## 23.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch18-architecture-evolution-and-economics.md#sec_ch_18) (Architecture Evolution and Economics): evolving solutions over time.
- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy): the enterprise view of the cloud estate.
- <span data-source="iso-iec-21031">ISO/IEC 21031:2024</span>: software carbon intensity.
- <span data-source="ghg-protocol-corporate-standard">GHG Protocol</span>: greenhouse gas accounting.

---

← [22. Documenting Infrastructure Architecture](ch22-documenting-infrastructure.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
