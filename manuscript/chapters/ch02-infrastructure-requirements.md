← [1. Cloud and Network Architecture Foundations](ch01-cloud-and-network-architecture-foundations.md) · [Contents](../../README.md) · [3. Cloud Service Models and Building Blocks](ch03-cloud-service-models-and-building-blocks.md) →

<a id="sec-infrastructure-requirements"></a>

# 2. Infrastructure Requirements

Infrastructure designs fail most often because nobody stated what they had to achieve. “Highly available” and “fast” are wishes, not requirements. This chapter turns them into numbers that a design can meet and a test can check. It covers quality attributes of infrastructure, capacity and growth, latency budgets, and compliance and residency requirements. It ends with turning requirements into tests and with the requirements of the retailer’s store edge platform.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution design starts and its targets are stated only as adjectives.
> - Teams disagree about how much capacity, redundancy or recovery a solution needs.
> - A service is slow and nobody can say where the time goes.
> - Auditors ask where data is stored and the answer depends on whom you ask.
> - Infrastructure passes its tests but fails in production.

> [!TIP]
>
> ### Key Takeaway
>
> Infrastructure requirements are measurable targets for availability, recovery, performance, capacity, security, cost and compliance. Each comes from a business need, has a number and a measurement, and leads to a test. Requirements stated this way let architects compare designs on evidence and let operations know when the design is failing.

<a id="sec-quality-attributes"></a>

## 2.1 Quality Attributes of Infrastructure

Quality attributes describe how well a solution works rather than what it does. This section describes those that infrastructure carries most. <a href="#fig-2-1">Figure 2.1</a> lists the quality attributes, each with a measurable target.



<a id="fig-2-1"></a>

![Quality attributes that infrastructure carries, each stated as a measurable target](../../assets/diagrams/rendered/ch02-attributes.png)

*Figure 2.1: Quality attributes that infrastructure carries, each stated as a measurable target*



<a id="sec_2_1_1"></a>

### 2.1.1 Quality Attributes and Their Sources

**Definition.** A quality attribute is a property of a solution, such as availability or performance, that describes how well it works.

**Purpose.** It gives infrastructure design a target beyond “it runs”.

**What it includes.** Availability, recovery, performance, capacity, security, cost and operability. A source for each target: an impact tolerance, a service level, a contract or a law. An owner who can trade one attribute against another. <span data-source="iso-iec-25010">ISO/IEC 25010:2023</span> defines a product quality model with nine characteristics.

**Why it is needed.** Quality attributes compete. More regions raise availability and cost; more encryption raises security and latency. Stating them together lets owners choose the trade-off.

<a id="sec_2_1_2"></a>

### 2.1.2 Availability Targets

**Definition.** An availability target is the share of time a service must be usable, measured over a stated period.

**Purpose.** It sets how much redundancy the design needs.

**What it includes.** A percentage, such as 99.9 % per month, which allows about 43 minutes of downtime. A definition of “usable”: the service answers correctly within a latency limit. Measurement from the user’s side, not from component health. Planned maintenance rules. <a href="ch15-availability-and-multi-zone.md#sec-availability-design">Chapter 15</a> covers availability design.

**Why it is needed.** Each extra nine multiplies cost. A target of 99.99 % allows about 4 minutes a month, which few teams can meet without automated failover. Choose the target from the business need, not from habit.

<a id="sec_2_1_3"></a>

### 2.1.3 Recovery Objectives

**Definition.** Recovery objectives are the <span data-term="recovery-point-objective">recovery point objective</span> and the <span data-term="recovery-time-objective">recovery time objective</span> of a service.

**Purpose.** They set how much data loss and downtime a disaster may cause.

**What it includes.** Recovery point objective (RPO): the maximum data loss, as a time. Recovery time objective (RTO): the maximum time to restore the service. Their link to the <span data-term="impact-tolerance">impact tolerance</span> of the business service. Objectives for each data store, not only for the service. <a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a> covers disaster recovery design.

**Why it is needed.** Recovery objectives drive replication, backup and second-region designs. An RPO of zero needs synchronous replication, which adds latency; an RPO of minutes allows asynchronous replication.

<a id="sec_2_1_4"></a>

### 2.1.4 Security and Exposure Requirements

**Definition.** Security and exposure requirements state what the infrastructure must protect and who may reach it.

**Purpose.** They make security a design input rather than a later review.

**What it includes.** Data classification of the solution’s stores. Which endpoints may be public. Encryption in transit and at rest, and who holds the keys. Identity requirements for people and workloads. Logging and retention needs. Requirements from the security architecture (the *Security Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture)).

**Why it is needed.** Security requirements stated as “secure” lead to arguments at review. Stated as “no public endpoints except the web entry point” they become design rules and tests.

<a id="sec_2_1_5"></a>

### 2.1.5 Cost and Operability Requirements

**Definition.** Cost and operability requirements state what the solution may cost and how easily it must be run and changed.

**Purpose.** They keep designs affordable and maintainable.

**What it includes.** A budget or a cost per unit, such as per order or per store. Limits on licences or committed spend. Deployment frequency and lead time for changes. Observability needs: what must be measured and alerted. Skills available to run the solution.

**Why it is needed.** Cost is a quality attribute like the others. A design that meets every other target at twice the budget has failed one requirement.

**Example.** The order platform’s requirements listed 14 quality targets on one page: availability 99.9 % per month, RPO 5 minutes, RTO 1 hour, checkout response under 800 ms at the 95th percentile, and cost per order. Each target named its source.

> [!WARNING]
>
> ### Common Pitfall
>
> Requirements as adjectives. A design document asks for a “highly available, scalable and secure” platform. The team builds three regions; the business needed one region with fast recovery. State targets as numbers with sources.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to set the availability target of a new service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | From the business impact of downtime | Important business services with known impact | Justified target; needs impact analysis |
> | From the service level promised to customers | External services with contracts | Clear target; may exceed what the business needs |
> | From the platform’s standard tiers | Internal services on standard platforms | Quick and consistent; may not fit unusual services |

*Developed as a case:* [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html).

<a id="sec-capacity-and-growth"></a>

## 2.2 Capacity and Growth

Capacity requirements state how much load a solution must handle now and later. This section describes how to express load, peaks and growth. <a href="#fig-2-2">Figure 2.2</a> turns business volumes into capacity targets, with peaks and growth.



<a id="fig-2-2"></a>

![From business volumes to capacity targets, with peaks and growth](../../assets/diagrams/rendered/ch02-capacity.png)

*Figure 2.2: From business volumes to capacity targets, with peaks and growth*



<a id="sec_2_2_1"></a>

### 2.2.1 Load from Business Volumes

**Definition.** Load from business volumes is the translation of business events, such as orders or store transactions, into infrastructure load.

**Purpose.** It ties capacity to things the business can forecast.

**What it includes.** Business events and their volumes per hour or day. Requests, messages and data written per event. Calls to dependent services per event. Background work such as reports and batch jobs. A load model that multiplies them.

**Why it is needed.** Business owners forecast orders, not requests per second. A load model that starts from orders lets them check and update the forecast.

<a id="sec_2_2_2"></a>

### 2.2.2 Peaks and Patterns

**Definition.** Peaks and patterns describe how load varies by hour, day and season.

**Purpose.** They set the capacity that must be available at the worst moment.

**What it includes.** Daily peaks, such as lunch and evening for a web shop. Weekly patterns. Seasonal peaks, such as December and promotional days. Peaks caused by events, such as a marketing campaign or a price change in all stores. The ratio of peak to average load.

**Why it is needed.** Designing for average load fails on the busiest day. A web shop’s December peak can be several times its yearly average; store systems peak on Saturdays.

<a id="sec_2_2_3"></a>

### 2.2.3 Growth over the Design Life

**Definition.** Growth over the design life is the expected increase in load during the period a design must serve without major change.

**Purpose.** It avoids designs that are full within a year.

**What it includes.** Business growth forecasts. New channels, countries or products. Data growth, which often exceeds transaction growth. A design life, such as three years. Points at which the design must change, such as a database size limit.

**Why it is needed.** Elastic cloud services absorb growth in compute easily. Data stores, network links and quotas often do not, so growth requirements matter most for them.

<a id="sec_2_2_4"></a>

### 2.2.4 Headroom

**Definition.** <span data-term="headroom">Headroom</span> is spare capacity kept above the expected peak.

**Purpose.** It absorbs forecast errors, failures and sudden spikes.

**What it includes.** A margin above peak, such as 30 %. Capacity to lose one zone and still serve the peak. Time needed to add capacity, such as scaling minutes for containers or weeks for a dedicated link. Quotas and service limits that cap scaling (<a href="ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a>).

**Why it is needed.** Headroom costs money when idle. Elastic services need less standing headroom but still need quota headroom, because an autoscaler cannot pass a provider limit.

<a id="sec_2_2_5"></a>

### 2.2.5 Capacity Requirements for Data and Networks

**Definition.** Capacity requirements for data and networks state storage volumes, growth and bandwidth between places.

**Purpose.** They cover the parts of a design that scale slowest.

**What it includes.** Data volume now and at the end of the design life. Write and read rates. Backup volumes and retention. Bandwidth between regions, to colocation and to stores. Bandwidth during recovery, such as a full restore or resynchronization.

**Why it is needed.** Recovery traffic is often the largest network load a solution creates. A restore that needs ten times the normal bandwidth can turn a 1-hour RTO into a day.

**Example.** The order platform’s load model started from orders: about 9 service calls and 4 database writes per order. December’s peak hour was about four times the yearly average, and the design kept enough headroom to lose one zone at that peak.

> [!WARNING]
>
> ### Common Pitfall
>
> Forgetting the recovery load. A design sizes the link to the second region for normal replication. During a recovery test, resynchronizing the database takes 14 hours instead of one. Size links for recovery as well as normal running.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much headroom to keep in a solution’s capacity.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Enough to lose one zone at peak | Services with zone-level redundancy | Survives zone failures; capacity cost of about one extra zone share |
> | A fixed margin above peak | Services without zone redundancy needs | Simple; may not cover failures |
> | Elastic scaling with quota headroom only | Stateless services on elastic platforms | Lowest standing cost; depends on scaling speed and quotas |

<a id="sec-latency-budgets"></a>

## 2.3 Latency Budgets

Latency is how long a request takes. A budget divides the time a user can wait among the parts of the path. This section describes how to set and use latency budgets. <a href="#fig-2-3">Figure 2.3</a> divides the end-to-end latency target among the parts of the request path.



<a id="fig-2-3"></a>

![A latency budget divides the end-to-end target among the parts of the request path](../../assets/diagrams/rendered/ch02-budget.png)

*Figure 2.3: A latency budget divides the end-to-end target among the parts of the request path*



<a id="sec_2_3_1"></a>

### 2.3.1 End-to-End Latency Targets

**Definition.** An end-to-end latency target is the time a user or system may wait for a response, measured at a stated percentile.

**Purpose.** It defines performance from the user’s side.

**What it includes.** The target, such as 800 ms. The percentile, such as the 95th or 99th, because averages hide slow requests. The operation it applies to, such as checkout or stock lookup. The place it is measured, such as the browser or the till.

**Why it is needed.** An average of 200 ms can hide one request in twenty taking three seconds. Percentiles show what the slowest users experience.

<a id="sec_2_3_2"></a>

### 2.3.2 The Latency Budget

**Definition.** A <span data-term="latency-budget">latency budget</span> is the division of an end-to-end target among the components of the request path.

**Purpose.** It gives each team a target it can own and test.

**What it includes.** Each step on the path: network, entry, load balancing, services, database, external calls. Time allotted to each. A reserve for variation. Measurements that show actual time per step. A rule that a team exceeding its share must find time elsewhere or negotiate.

**Why it is needed.** Without a budget, each team optimizes its own part and nobody owns the total. With one, slow steps become visible and their owners known.

<a id="sec_2_3_3"></a>

### 2.3.3 Distance and Physics

**Definition.** Distance and physics are the limits that geography and network paths place on latency.

**Purpose.** They set what no design can improve.

**What it includes.** Round-trip time between regions, which grows with distance. Round trips per request, which multiply that time. Paths through hubs or security services, which add distance. Cellular links, which add latency and variation. Placing data near users and compute (<a href="ch07-storage-and-stateful-workloads.md#sec-storage-and-state">Chapter 7</a>).

**Why it is needed.** A service that makes ten calls to a database in another region pays the round trip ten times. Reducing round trips usually helps more than faster servers.

<a id="sec_2_3_4"></a>

### 2.3.4 Latency on Degraded Paths

**Definition.** Latency on degraded paths is the response time a solution must achieve when it runs on backup links or a recovery region.

**Purpose.** It keeps performance acceptable during failures, not only in normal running.

**What it includes.** Targets for backup links, such as cellular at stores. Targets after a regional failover, when users may be farther away. Which operations may slow down and which may not. Tests on the degraded path.

**Why it is needed.** Many designs meet their targets only on the primary path. Users notice failures through slowness first, so degraded targets are part of the requirement.

<a id="sec_2_3_5"></a>

### 2.3.5 Throughput Targets

**Definition.** A throughput target is the volume of work a solution must complete per unit of time.

**Purpose.** It complements latency for batch, streaming and bulk work.

**What it includes.** Requests, messages or records per second. Batch windows, such as replenishment finishing before stores open. Data transfer rates for backups and migrations. Limits imposed by downstream systems.

**Why it is needed.** Latency and throughput trade off. Batching raises throughput but delays each item, so both targets must be stated.

**Example.** The retailer set a latency budget for checkout. It gave 80 ms to reach the entry point and 20 ms to entry and load balancing. Services had 400 ms, the database 150 ms and payment calls 150 ms. The first test showed the database step at 310 ms, from 14 queries per checkout. The team cut them to 6 before go-live.

> [!WARNING]
>
> ### Common Pitfall
>
> Budgets only for the happy path. Store stock lookups meet their target on fibre. On the cellular backup link they take three seconds, and staff stop using handhelds. Set targets for degraded paths too.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide at which percentile to state latency targets.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | 95th percentile | Most interactive services | Covers most users; slowest 5 % unbounded |
> | 99th percentile | Services where slow requests cost sales or safety | Protects nearly all users; harder and costlier to meet |
> | Average with a maximum | Batch or internal services | Simple; hides variation |

*Developed as a case:* [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html).

<a id="sec-compliance-and-residency"></a>

## 2.4 Compliance and Residency Requirements

Laws, contracts and policies limit where data may live and how infrastructure must be run. This section describes how to turn them into design requirements. <a href="#fig-2-4">Figure 2.4</a> leads from laws, contracts and policies to design requirements and evidence.



<a id="fig-2-4"></a>

![From laws, contracts and policies to design requirements and evidence](../../assets/diagrams/rendered/ch02-residency.png)

*Figure 2.4: From laws, contracts and policies to design requirements and evidence*



<a id="sec_2_4_1"></a>

### 2.4.1 Data Residency Requirements

**Definition.** Data residency requirements state where a solution’s data may be stored and processed.

**Purpose.** They decide which regions and services a design may use.

**What it includes.** Allowed countries or regions for each data class. Rules for backups, replicas and logs, which often leave the primary region. Rules for support access from other countries. Transfers of personal data under the <span data-source="eu-regulation-2016-679">GDPR</span>. The enterprise’s sovereignty levels (the *Enterprise Cloud Strategy Handbook*, <a href="ch17-performance-capacity-and-observability.md#sec-performance-capacity">Chapter 17</a> (Sovereignty, Regulation and Data Residency)).

**Why it is needed.** Residency is often broken by copies: a backup in another region, a log export, a support ticket attachment. Requirements must cover every copy.

<a id="sec_2_4_2"></a>

### 2.4.2 Regulatory Requirements on Operations

**Definition.** Regulatory requirements on operations are rules on how infrastructure must be run, tested and reported.

**Purpose.** They add evidence and testing to the design.

**What it includes.** Resilience testing and incident reporting under rules such as <span data-source="eu-directive-2022-2555">NIS2</span>. Logging and retention periods. Change control for regulated systems. Payment card rules for systems in the card data path. Third-party oversight of providers.

**Why it is needed.** These rules rarely name technologies. They require evidence that the design meets its targets, so tests and logs become part of the requirement.

<a id="sec_2_4_3"></a>

### 2.4.3 Encryption and Key Requirements

**Definition.** Encryption and key requirements state what must be encrypted and who controls the keys.

**Purpose.** They decide key services and their placement.

**What it includes.** Encryption at rest and in transit. Provider-managed, customer-managed or externally held keys. Key rotation. Separation of key administrators from data administrators. <a href="ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a> covers encryption design.

**Why it is needed.** Customer-managed keys add operational work and failure modes: a deleted key makes data unreadable. Use them where the requirement justifies the work.

<a id="sec_2_4_4"></a>

### 2.4.4 Audit and Evidence Requirements

**Definition.** Audit and evidence requirements state what proof the solution must produce that it meets its requirements.

**Purpose.** They make compliance checkable without manual collection.

**What it includes.** Configuration evidence from policy engines. Test results for recovery and failover. Access logs. Data location reports. Retention of evidence for audit periods.

**Why it is needed.** Evidence produced automatically from the platform costs little. Evidence gathered by hand before each audit costs weeks and is often wrong.

<a id="sec_2_4_5"></a>

### 2.4.5 Contractual Requirements

**Definition.** Contractual requirements are obligations from contracts with customers, partners and suppliers that affect infrastructure.

**Purpose.** They bring external promises into the design.

**What it includes.** Service levels promised to customers or partners. Data handling terms with marketplace sellers. Provider terms, such as support levels and data location commitments. Software licence terms that restrict where products may run (the *Enterprise Cloud Strategy Handbook*, <a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a> (Business Cases, Contracts and Licensing)).

**Why it is needed.** Licence terms surprise designers most. A database licensed per physical core can cost several times more on shared cloud hosts.

**Example.** The retailer’s order platform kept personal data in its two EU regions, including backups and logs. Its card payment path used a payment provider’s hosted page, which kept the platform out of the card data environment.

> [!WARNING]
>
> ### Common Pitfall
>
> Residency for the database only. A design keeps order data in EU regions. Logs with customer emails go to a monitoring service in another continent. Cover logs, backups, replicas and support access.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to meet a strict data residency requirement.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider regions in the allowed area | Provider offers regions and services there | Standard services; relies on provider commitments |
> | Sovereign or national offering | Law or customers require local control | Stronger assurance; fewer services, higher cost |
> | Customer-held keys with standard regions | Residency is met; control of access is the concern | Keeps services; adds key management work |

<a id="sec-requirements-into-tests"></a>

## 2.5 Turning Requirements into Tests

A requirement that cannot be tested cannot be trusted. This section describes how infrastructure requirements become tests run before and after go-live. <a href="#fig-2-5">Figure 2.5</a> links each requirement to a test run before go-live and then repeatedly.



<a id="fig-2-5"></a>

![Each requirement leads to a test, run before go-live and then repeatedly](../../assets/diagrams/rendered/ch02-tests.png)

*Figure 2.5: Each requirement leads to a test, run before go-live and then repeatedly*



<a id="sec_2_5_1"></a>

### 2.5.1 Testable Requirements

**Definition.** A testable requirement states a target, a measurement and a condition under which it applies.

**Purpose.** It lets anyone check whether the design meets it.

**What it includes.** The target, such as an RTO of 1 hour. The measurement, such as time from failure declaration to service answering. The condition, such as loss of the primary region at peak load. The test that checks it.

**Why it is needed.** “The system recovers quickly” cannot be tested. “Order service answers in the second region within 1 hour of a declared regional failure” can.

<a id="sec_2_5_2"></a>

### 2.5.2 Load and Performance Tests

**Definition.** Load and performance tests apply expected and peak load and measure latency and throughput.

**Purpose.** They check capacity and latency requirements before users find the limits.

**What it includes.** Tests at expected peak plus headroom. Tests with one zone lost. Measurements per step of the latency budget. Tests of autoscaling speed and quotas. Repeated tests after major changes.

**Why it is needed.** Load tests in a small environment prove little. Test in an environment that matches production in the dimensions that matter, such as database size and zone layout.

<a id="sec_2_5_3"></a>

### 2.5.3 Failover and Recovery Tests

**Definition.** Failover and recovery tests cause or simulate failures and measure whether the solution meets its availability and recovery objectives.

**Purpose.** They prove recovery rather than assuming it.

**What it includes.** Zone loss tests. Database failover tests. Regional failover and failback. Restores from backups, including immutable copies. Tests of dependencies, such as identity and DNS. <a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a> covers recovery testing.

**Why it is needed.** Recovery that has never been tested usually fails the first time. The first test is a learning exercise; plan it as one.

<a id="sec_2_5_4"></a>

### 2.5.4 Policy and Configuration Tests

**Definition.** Policy and configuration tests check that the deployed infrastructure matches security, residency and design rules.

**Purpose.** They detect drift and violations continuously.

**What it includes.** Policy-as-code rules for regions, encryption and public endpoints. Checks of decision records that can be tested (<a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>). Reports of violations with owners. Blocking rules in pipelines for critical policies.

**Why it is needed.** Configuration tests run every day at almost no cost. They catch changes made in a hurry that no review saw.

<a id="sec_2_5_5"></a>

### 2.5.5 Requirements in Operation

**Definition.** Requirements in operation are the targets monitored after go-live, with alerts when they are at risk.

**Purpose.** They keep requirements true as load and design change.

**What it includes.** Service level indicators for availability and latency. Capacity trends against headroom. Cost per unit against target. Regular reports to the service owner. Reviews of targets when the business changes.

**Why it is needed.** Requirements are not finished at go-live. A target that is monitored stays a requirement; one that is not becomes a forgotten line in a document.

**Example.** Each of the order platform’s 14 targets had a test. Three ran before every release, five ran monthly, and six were monitored continuously with alerts to the on-call team.

> [!WARNING]
>
> ### Common Pitfall
>
> Tests that cannot fail. A recovery test restores a database into an empty environment and calls it a success. Nobody checks that the application can use the restored data. Define success from the user’s side.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how often to run failover tests for an important service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Before go-live and yearly | Services with stable designs and low change | Low effort; skills and assumptions may decay between tests |
> | Quarterly | Important services with frequent change | Keeps recovery current; needs planning and some risk |
> | Continuously, with automated fault injection | Mature teams with strong automation | Strongest confidence; high investment and careful limits |

*Developed as a case:* [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html).

<a id="sec-store-edge-requirements"></a>

## 2.6 Worked Example — Requirements for the Store Edge Platform

**Context and constraints.** In year 1 the retailer designed a store edge platform: one small node per store running lightweight Kubernetes, with two nodes in the 12 largest stores. The *Enterprise Cloud Strategy Handbook*, <a href="ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a> (Edge, Stores and Workplace Infrastructure), describes the kit. It would run the till back end, local stock and prices, label printing and handheld scanning. Stores had to keep selling for 2 hours without the network. The 220 stores used about 1,300 tills and 2,900 handhelds.

**Approach.** The edge architect wrote requirements with store operations, the payment team and the platform team. Each requirement named its source and its test.

<a id="tbl-2-1"></a>



Table 2.1: The retailer’s store requirements with their sources and tests

| Requirement | Target | Source | Test |
|:---|:---|:---|:---|
| Selling without the network | 2 hours, all payment types within offline limits | Store sales impact tolerance | Monthly WAN-off test in pilot stores |
| Till transaction response | Under 300 ms at the 95th percentile | Store operations | Load test with Saturday peak |
| Price changes reach stores | Within 15 minutes; 72 hours of scheduled prices held locally | Pricing team | Change and outage test |
| Node replacement | Next business day, store keeps selling meanwhile | Platform team | Node failure drill |
| Store data at rest | Encrypted; keys not stored on the node | Security architecture | Configuration check |



**Decisions.** Till, stock and price services ran locally and synchronized with the cloud. Requirements covered degraded paths: the 5G backup link and a failed node. Two of the eleven requirements needed design changes after the first tests. <a href="#fig-2-6">Figure 2.6</a> pairs the store edge requirements with their tests and shows the missing one.



<a id="fig-2-6"></a>

![Store edge requirements and their tests. Dashed arrows: the missing requirement and its fix](../../assets/diagrams/rendered/ch02-edge.png)

*Figure 2.6: Store edge requirements and their tests. Dashed arrows: the missing requirement and its fix*



**Failure scenario.** The requirements set no latency target for handheld stock lookups. The first build sent lookups to the central stock service. On the cellular backup link they took 2 to 3 seconds, and pilot staff went to the stockroom instead. A twelfth requirement set local lookups under 500 ms at the 95th percentile on any link.

**Outcome.** The 12 requirements, each with a test, became the acceptance checklist for every store rollout wave. The monthly WAN-off test in pilot stores became part of operations.

> [!NOTE]
>
> ### Review Checklist — Infrastructure Requirements
>
> - □ Every quality target has a number, a measurement and a source.
> - □ Availability is measured from the user’s side.
> - □ Recovery objectives exist for each data store as well as the service.
> - □ Load models start from business volumes and include peaks and growth.
> - □ Latency budgets divide end-to-end targets among the steps of the path.
> - □ Targets cover degraded paths, such as backup links and recovery regions.
> - □ Residency covers backups, logs, replicas and support access.
> - □ Each requirement has a test, and targets are monitored after go-live.

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- Infrastructure requirements are measurable targets for availability, recovery, performance, capacity, security, cost and compliance.
- Capacity starts from business volumes, with peaks, growth and recovery load.
- Latency budgets give each part of the path a share that its owner can test.
- Residency and regulatory requirements cover every copy of data and need evidence.
- Each requirement leads to a test before go-live and monitoring after.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  Which of your services have availability targets measured from the user’s side?
2.  What is the recovery load on your network links, and has anyone measured it?
3.  Where do your logs and backups go, and does that meet your residency rules?
4.  Which latency targets apply when your sites run on backup links?
5.  Which of your requirements has never been tested?

<a id="sec_2_8"></a>

## 2.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 1](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch01-architecture-requirements.md#sec_ch_1) (Architecture Requirements): quality attributes and requirements for whole solutions.
- *Data Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery) (Backup, Restore and Disaster Recovery): recovery objectives for data stores.
- *Security Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture): security requirements for cloud designs.
- <span data-source="iso-iec-25010">ISO/IEC 25010:2023</span>: the product quality model and its characteristics.

---

← [1. Cloud and Network Architecture Foundations](ch01-cloud-and-network-architecture-foundations.md) · [Contents](../../README.md) · [3. Cloud Service Models and Building Blocks](ch03-cloud-service-models-and-building-blocks.md) →
