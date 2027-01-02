← [The Cloud and Network Architect Role](../front-matter/cloud-network-architect-role.md) · [Contents](../../README.md) · [2. Infrastructure Requirements](ch02-infrastructure-requirements.md) →

<a id="sec-foundations"></a>

# 1. Cloud and Network Architecture Foundations

A strategy says which providers, places and networks the enterprise uses. A solution still needs someone to decide how its compute, storage and networks fit together. That person is the cloud and network architect. This chapter describes what the architect decides and the views used to describe infrastructure. It explains how solution designs build on the landing zone and how decisions are recorded. It closes with a working method and the infrastructure design of the retailer’s new order platform.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A new solution needs compute, storage and networks, and nobody owns the design as a whole.
> - A design review finds that each team chose its own network and recovery approach.
> - Architects describe applications well but leave infrastructure to whoever builds it.
> - A platform team offers a landing zone and teams do not know what it already decides.
> - The enterprise wants infrastructure decisions recorded and reviewable.

> [!TIP]
>
> ### Key Takeaway
>
> The cloud and network architect turns enterprise choices into one coherent infrastructure design for a solution. The design builds on the landing zone, states its quality targets and records each hard-to-reverse decision. A short, repeatable working method makes the design reviewable and keeps it true as the solution changes.

<a id="sec-what-this-architect-decides"></a>

## 1.1 What This Architect Decides

The architect’s scope sits between the enterprise strategy and the engineers who build. This section describes what falls inside it. <a href="#fig-1-1">Figure 1.1</a> places the architect’s decisions between the enterprise choices above and engineering below.



<a id="fig-1-1"></a>

![What the cloud and network architect decides, between enterprise choices above and engineering below](../../assets/diagrams/rendered/ch01-decides.png)

*Figure 1.1: What the cloud and network architect decides, between enterprise choices above and engineering below*



<a id="sec_1_1_1"></a>

### 1.1.1 The Solution Infrastructure Design

**Definition.** The <span data-term="solution-infrastructure-design">solution infrastructure design</span> is the set of decisions on where a solution runs, how its parts connect and how it meets its targets.

**Purpose.** It makes one person accountable for infrastructure choices that span teams.

**What it includes.** Compute choices for each component. Storage and database services and where data lives. Network layout inside the cloud and links to other places. Traffic paths from users to services. Availability, recovery, performance and cost targets and how the design meets them. Identity and security controls built into the design.

**Why it is needed.** Without a single design, each team chooses its own patterns. The solution then has three ways to load balance, two recovery approaches and no one who can explain the whole.

<a id="sec_1_1_2"></a>

### 1.1.2 Decisions Taken Above the Solution

**Definition.** Decisions taken above the solution are enterprise choices that the architect applies rather than makes.

**Purpose.** They keep solution designs consistent with the strategy.

**What it includes.** Providers and sourcing (the *Enterprise Cloud Strategy Handbook*, <a href="ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a> (Sourcing Models and Provider Selection)). Placement policy. Landing zone, organization structure and guardrails. Enterprise network, interconnects and address plan. Standards catalogue and base images. Resilience tiers and impact tolerances.

**Why it is needed.** The architect works inside these choices. When a solution cannot meet its needs within them, the architect raises an exception or proposes a strategy change instead of a workaround.

<a id="sec_1_1_3"></a>

### 1.1.3 Decisions Left to Engineering

**Definition.** Decisions left to engineering are the build choices that the design constrains but does not fix.

**Purpose.** They let engineers choose tools and code while the design keeps its intent.

**What it includes.** Infrastructure as code modules and their structure. Cluster configuration details. Network rules written as code. Monitoring dashboards and alert rules. Runbook steps. The *Infrastructure Engineering Handbook* covers these.

**Why it is needed.** A design that specifies every setting becomes outdated before it is built. A design that states intent, constraints and quality targets leaves room for engineers and stays valid longer.

<a id="sec_1_1_4"></a>

### 1.1.4 The Architect’s Scope across Places

**Definition.** The architect’s scope across places is the range of places that one solution design may cover.

**Purpose.** It treats cloud, colocation and edge as parts of one design when a solution spans them.

**What it includes.** Cloud regions and zones. Colocation hubs and data centre networks. Store or site edge nodes. SaaS services the solution depends on. Links between all of them.

**Why it is needed.** Many solutions span places: an order platform in the cloud talks to warehouse systems in colocation and store back ends at the edge. The design covers every place the solution’s paths cross.

<a id="sec_1_1_5"></a>

### 1.1.5 Working with Other Architects

**Definition.** Working with other architects is the division of work between the cloud and network architect and the solution, security and data architects.

**Purpose.** It avoids gaps and duplicated designs.

**What it includes.** The solution architect owns the application structure and integration. The security architect owns threat models and control choices. The data architect owns data models, stores and data flows. The cloud and network architect owns where and how they run and connect. The *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture), shows the solution architect’s view.

**Why it is needed.** In small teams one person holds several of these roles. The split still helps, because each view asks different questions.

**Example.** The retailer named a cloud and network architect for each of its four largest solutions in year 1: the order platform, the store edge platform, the data platform and the integration platform. Each architect owned one design and joined the design authority when it was reviewed.

> [!WARNING]
>
> ### Common Pitfall
>
> Designing the enterprise again. A solution architect chooses a new provider for one service because its managed queue looks better. The choice bypasses sourcing and exit planning. Apply enterprise choices and raise an exception when they do not fit.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who owns the infrastructure design of a solution.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | A named cloud and network architect | Large or critical solutions spanning teams and places | Clear accountability; needs scarce skills |
> | The solution architect | Small solutions with simple infrastructure | One owner for the whole; infrastructure may get less attention |
> | The platform team | Solutions built entirely on standard platform patterns | Consistent and quick; less fit for unusual needs |

<a id="sec-views-of-infrastructure"></a>

## 1.2 Views of Infrastructure Architecture

Infrastructure is described through several views, each for its own audience. This section describes the views and how they relate. <a href="#fig-1-2">Figure 1.2</a> shows the views of one design, each answering its own question.



<a id="fig-1-2"></a>

![Views of infrastructure architecture, each answering one question about the same design](../../assets/diagrams/rendered/ch01-views.png)

*Figure 1.2: Views of infrastructure architecture, each answering one question about the same design*



<a id="sec_1_2_1"></a>

### 1.2.1 The Placement View

**Definition.** The placement view shows where each component of a solution runs: which provider, region, zone, cluster or site.

**Purpose.** It answers where things are, which every other view needs.

**What it includes.** Components and their runtime, such as a cluster, a function or a managed database. Regions, zones and sites. Accounts or subscriptions. Edge nodes and colocation racks when used. Data stores and their locations.

**Why it is needed.** The placement view is the base for discussions of latency, residency and recovery. It changes when a component moves, so it must be easy to update.

<a id="sec_1_2_2"></a>

### 1.2.2 The Network View

**Definition.** The network view shows the networks a solution uses and the links between them.

**Purpose.** It shows how components can reach each other and the outside world.

**What it includes.** Virtual networks and subnets. Hubs, transit and peering. Private endpoints to managed services. Links to colocation, stores and partners. Internet entry and exit points. Address ranges.

**Why it is needed.** The network view is where hidden paths appear. Drawing it often reveals a link that nobody remembers approving or a service reachable from the internet by mistake.

<a id="sec_1_2_3"></a>

### 1.2.3 The Traffic View

**Definition.** The traffic view shows how requests travel from users and systems through the solution.

**Purpose.** It explains latency, failover and where controls apply on each path.

**What it includes.** Entry points such as DNS, content delivery and firewalls. Load balancers and gateways. Service-to-service calls. Calls to external services. The path taken during a failover.

**Why it is needed.** The traffic view is the one used during incidents. A view that shows only the normal path leaves teams guessing when a region or link fails.

<a id="sec_1_2_4"></a>

### 1.2.4 The Resilience View

**Definition.** The resilience view shows failure domains, redundancy and recovery paths for a solution.

**Purpose.** It shows how the design meets its availability and recovery targets.

**What it includes.** Zones and regions used. Redundant components and their failover. Data replication and backups. Dependencies on shared services, such as identity and DNS. Recovery steps and their expected times.

**Why it is needed.** Resilience views expose single points of failure that other views hide. A shared service in one zone often appears only here.

<a id="sec_1_2_5"></a>

### 1.2.5 Security and Cost Views

**Definition.** Security and cost views show who can reach what, and what drives the solution’s spending.

**Purpose.** They let security and finance reviewers check the design in their own terms.

**What it includes.** Security view: identities, trust zones, private and public endpoints, encryption and keys. Cost view: main cost drivers, such as compute, storage, data transfer and licences, with expected volumes. Both views use the same components as the others.

**Why it is needed.** Reviewers who see only an application diagram cannot judge security or cost. Separate views with shared components let each reviewer find what they need quickly.

<a id="sec_1_2_6"></a>

### 1.2.6 Consistency between Views

**Definition.** Consistency between views means that every view describes the same components with the same names.

**Purpose.** It keeps views from drifting into separate, contradictory pictures.

**What it includes.** One list of components with stable names. Views generated or checked from that list where possible. Views stored with the design records. A rule that a change updates every affected view. <a href="ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a> covers documentation in depth.

**Why it is needed.** Views drawn by hand drift apart within months. Generating them from code and accounts, or checking them against a component list, keeps them aligned.

**Example.** For the order platform the retailer’s architect kept six views on one page each. The resilience view showed that the identity service it relied on ran in one region, a fact absent from the other views.

> [!WARNING]
>
> ### Common Pitfall
>
> One diagram for every audience. A crowded diagram shows networks, traffic, security zones and costs together. Nobody can read it, and incidents rely on memory. Keep separate views over one component list.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how many infrastructure views a solution design needs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Placement, network and traffic only | Small solutions with low risk | Quick; resilience and cost questions answered informally |
> | All six views | Critical or regulated solutions | Complete and reviewable; more effort to keep current |
> | Views on request | Solutions on standard platform patterns | Little effort; risk of missing a view when it matters |

<a id="sec-building-on-the-landing-zone"></a>

## 1.3 Building on the Landing Zone

Most cloud solutions start inside a landing zone that the platform team runs. This section describes what the landing zone gives a solution and what it leaves to the design. <a href="#fig-1-3">Figure 1.3</a> separates what the landing zone provides from what the solution design adds.



<a id="fig-1-3"></a>

![What the landing zone provides and what the solution design adds on top](../../assets/diagrams/rendered/ch01-lz.png)

*Figure 1.3: What the landing zone provides and what the solution design adds on top*



<a id="sec_1_3_1"></a>

### 1.3.1 What the Landing Zone Provides

**Definition.** What the landing zone provides is the set of shared foundations a solution receives when its accounts are created.

**Purpose.** It saves each solution from building identity, networks, logging and guardrails again.

**What it includes.** Accounts or subscriptions in the right part of the organization. Identity federation and roles. A connection to the regional transit hub with an assigned address range. Central logging and security tooling. Preventive and detective guardrails. Tags and budgets. The *Enterprise Cloud Strategy Handbook*, <a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a> (Landing Zones, Identity and Guardrails), covers its design.

**Why it is needed.** A <span data-term="landing-zone">landing zone</span> is a product that solutions consume. The architect reads its documentation before designing, as one reads the rules of a building before planning a room.

<a id="sec_1_3_2"></a>

### 1.3.2 What the Solution Design Adds

**Definition.** What the solution design adds is everything specific to the solution that the landing zone does not decide.

**Purpose.** It defines the solution’s own infrastructure on top of shared foundations.

**What it includes.** Compute services and their sizes. Data stores and their replication. Subnets within the assigned range. Load balancers, gateways and content delivery. Private endpoints to managed services. Recovery design and runbooks. Solution-specific roles for workloads.

**Why it is needed.** Most of a solution’s infrastructure decisions remain after the landing zone. The landing zone narrows them and removes the hardest shared ones.

<a id="sec_1_3_3"></a>

### 1.3.3 Guardrails as Design Constraints

**Definition.** Guardrails as design constraints are the landing zone policies that a solution design must respect.

**Purpose.** They tell the architect what is not allowed before a design is drawn.

**What it includes.** Allowed regions. Allowed services. Encryption requirements for storage and connections. Bans on public endpoints for certain resources. Required tags. Limits on network changes outside the assigned range. Detective rules that raise findings.

**Why it is needed.** Designs that ignore guardrails fail at deployment, late and expensively. Reading the policy set first is cheaper than redesigning after the first failed pipeline run.

<a id="sec_1_3_4"></a>

### 1.3.4 Asking for Exceptions and Changes

**Definition.** Asking for exceptions and changes is the route by which a solution requests something the landing zone does not allow or provide.

**Purpose.** It keeps the landing zone authoritative while allowing justified variation.

**What it includes.** A written request with the need, options considered and risk. Approval by the platform team and, for security exceptions, the security architect. An expiry date. A review of whether the exception should become a standard feature.

**Why it is needed.** Repeated exceptions are signals. When three solutions ask for the same thing, the landing zone usually needs a new feature rather than a fourth exception.

<a id="sec_1_3_5"></a>

### 1.3.5 Solutions outside the Landing Zone

**Definition.** Solutions outside the landing zone run in places it does not cover, such as colocation, edge or a second provider.

**Purpose.** They need the same foundations built or borrowed by other means.

**What it includes.** Identity and access for edge and colocation systems. Network segments from the site template. Logging and monitoring that reach central tools. Guardrails in a different form, such as configuration baselines. A clear statement of which landing zone rules apply and which do not.

**Why it is needed.** Solutions that span places often apply the landing zone only to their cloud part. The design must say how the other places meet the same intent.

**Example.** The order platform received four accounts: production, staging, development and shared tooling. Each had an address range from the cloud block and a transit hub connection. The design still needed 31 decisions of its own.

> [!WARNING]
>
> ### Common Pitfall
>
> Building beside the landing zone. A team creates its own accounts with a card payment to move faster. Logging, guardrails and network links are missing, and an audit finds three such accounts. Use the vending process and ask for exceptions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a solution should handle a landing zone feature it needs but lacks.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Request the feature from the platform team | The need is likely shared by other solutions | Benefits all; may take one or two releases |
> | Time-boxed exception with own build | The need is urgent and specific | Fast; adds a variation to maintain and retire |
> | Adapt the design to the zone | An equivalent approach exists within the zone | No exception; may cost performance or effort |

<a id="sec-decisions-and-records"></a>

## 1.4 Decisions and Their Records

Infrastructure decisions are often hard to reverse and costly to revisit. This section describes how to choose which ones to record and how. <a href="#fig-1-4">Figure 1.4</a> follows a decision from the need to a record that later reviews can test.



<a id="fig-1-4"></a>

![From a decision need to a recorded decision that later reviews can test](../../assets/diagrams/rendered/ch01-records.png)

*Figure 1.4: From a decision need to a recorded decision that later reviews can test*



<a id="sec_1_4_1"></a>

### 1.4.1 Which Decisions to Record

**Definition.** Which decisions to record is the rule that selects decisions worth a written record.

**Purpose.** It focuses effort on choices that matter later.

**What it includes.** Decisions that are expensive to reverse, such as a database service or a network topology. Decisions that depart from a standard or a reference architecture. Decisions others contested during design. Decisions with significant cost, risk or lock-in. Decisions that set constraints for other teams.

**Why it is needed.** Recording every setting buries the important decisions. A solution of moderate size usually has 15 to 40 decisions worth recording.

<a id="sec_1_4_2"></a>

### 1.4.2 The Decision Record

**Definition.** A decision record is a short document that states the context, the options, the choice and its consequences.

**Purpose.** It lets later readers understand why the design is as it is.

**What it includes.** Title and status. Context and forces. Options considered with their trade-offs. The decision and its reasons. Consequences, including risks and follow-up work. Links to related records and views. Formats such as <span data-source="madr-contributors-markdown-architectural-decision">MADR</span> provide a template.

**Why it is needed.** <span data-source="nygard-2011-documenting-architecture-decisions">Michael Nygard</span> proposed short records kept with the code. Records stored with the infrastructure code stay closer to reality than records in a separate wiki.

<a id="sec_1_4_3"></a>

### 1.4.3 Options and Trade-Offs

**Definition.** Options and trade-offs are the alternatives considered for a decision and what each gives up.

**Purpose.** They show that the decision was a choice, not a default.

**What it includes.** At least two real options, plus doing nothing when relevant. Effects on quality targets: availability, recovery, performance, security and cost. Effects on teams and skills. Effects on portability and exit. The evidence used, such as tests or provider documentation.

**Why it is needed.** A record with one option is a description. Readers trust a decision more when they can see what was rejected and why.

<a id="sec_1_4_4"></a>

### 1.4.4 Status and Supersession

**Definition.** Status and supersession describe how decision records change as the design evolves.

**Purpose.** They keep the record set accurate without rewriting history.

**What it includes.** Statuses such as proposed, accepted, superseded and deprecated. A new record that supersedes an old one rather than editing it. Links in both directions. A date and an owner for each change.

**Why it is needed.** Editing old decisions in place hides why the design changed. A superseded record explains what was learned.

<a id="sec_1_4_5"></a>

### 1.4.5 Decisions as Testable Statements

**Definition.** Decisions as testable statements are decisions written so that a check can confirm they still hold.

**Purpose.** They turn records into living constraints rather than history.

**What it includes.** Statements such as “no database has a public endpoint” or “all tier-one services run in three zones”. Checks in pipelines or policy engines. Reports that list violations. <a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a> covers fitness functions for infrastructure.

**Why it is needed.** Some decisions cannot be tested automatically, such as a provider choice. Many infrastructure decisions can, and testing them stops quiet drift.

**Example.** The order platform design held 31 decision records in the first version. Nine of them became automated checks, such as three zones for every production cluster and no public database endpoints.

> [!WARNING]
>
> ### Common Pitfall
>
> Records written after the fact. A team writes decision records a month after go-live to pass an audit. The records describe the result but not the options or reasons. Write records when the decision is made.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where infrastructure decision records live.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | With the infrastructure code | Teams work mostly in code repositories | Close to reality and reviewed with changes; less visible to non-engineers |
> | In a shared architecture repository | Many solutions and reviewers across teams | Easy to search and govern; can drift from the code |
> | Both, with links | Critical solutions with broad audiences | Visible and close to code; needs discipline to keep links current |

<a id="sec-working-method"></a>

## 1.5 The Architect’s Working Method

A repeatable method makes designs comparable and reviews quick. This section describes the steps from requirements to a reviewed design. <a href="#fig-1-5">Figure 1.5</a> sets out the working method from requirements to a design that stays true.



<a id="fig-1-5"></a>

![The architect’s working method from requirements to a design that stays true](../../assets/diagrams/rendered/ch01-method.png)

*Figure 1.5: The architect’s working method from requirements to a design that stays true*



<a id="sec_1_5_1"></a>

### 1.5.1 Starting from Requirements

**Definition.** Starting from requirements means collecting the solution’s quality targets and constraints before choosing any technology.

**Purpose.** It grounds design choices in measurable needs.

**What it includes.** Availability, recovery, latency and throughput targets. Expected load and growth. Data residency and compliance needs. Budget. Dependencies on other systems. <a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a> covers infrastructure requirements in detail.

**Why it is needed.** Designs that start from a favourite technology end up arguing for it. Designs that start from requirements can compare options on evidence.

<a id="sec_1_5_2"></a>

### 1.5.2 Reusing Reference Architectures

**Definition.** Reusing reference architectures means starting from a proven design for a similar solution rather than from a blank page.

**Purpose.** It speeds up design and reduces avoidable mistakes.

**What it includes.** The enterprise’s own reference designs, such as a standard web service or an event-driven integration. Provider reference architectures. Patterns from earlier solutions. Differences from the reference, recorded as decisions. <a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a> covers reference architectures.

**Why it is needed.** A <span data-term="reference-architecture">reference architecture</span> is a starting point, not a template to fill. Its value lies in reasons already worked out.

<a id="sec_1_5_3"></a>

### 1.5.3 Prototypes and Spikes

**Definition.** Prototypes and spikes are short experiments that test a risky assumption before the design commits to it.

**Purpose.** They replace argument with evidence.

**What it includes.** Load tests of a managed service at expected volume. Failover tests of a database option. Latency measurements between regions or sites. Cost estimates from a small deployment. A time limit, such as one or two weeks.

**Why it is needed.** A two-day test often settles a debate that would otherwise take weeks of meetings. It also shows limits that documentation does not mention.

<a id="sec_1_5_4"></a>

### 1.5.4 Reviews and Sign-Off

**Definition.** Reviews and sign-off are the checks that a design passes before it is built.

**Purpose.** They catch problems while changes are still cheap.

**What it includes.** Peer review by another architect. Review by security and, for important services, operations. Design authority review for decisions that set precedents or need exceptions. A checklist based on quality targets and standards. <a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a> covers well-architected reviews.

**Why it is needed.** Reviews work best on a short design: views on one page each and records of one or two pages. Long documents get skimmed.

<a id="sec_1_5_5"></a>

### 1.5.5 Keeping the Design True

**Definition.** Keeping the design true means updating views and records when the solution changes.

**Purpose.** It keeps the design useful during incidents, audits and later changes.

**What it includes.** Design updates as part of changes that alter placement, networks or recovery. Generated views from code and accounts. Fitness checks that detect drift. A yearly review of the design against reality. <a href="ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a> covers documentation that stays current.

**Why it is needed.** Designs that are not maintained mislead. A wrong diagram during an incident is worse than none.

**Example.** The order platform design took six weeks: two for requirements and constraints, two for options and prototypes, and two for views, records and reviews. The design authority approved it with three conditions.

> [!WARNING]
>
> ### Common Pitfall
>
> Skipping the prototype. A design assumes that a managed queue keeps order under load. Production testing shows it does not, and the order service needs a redesign. Test risky assumptions early.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much prototyping a solution design should include.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | None beyond reference designs | Standard solution on proven patterns | Fast; risk of surprises in unusual cases |
> | Targeted spikes on the top risks | Most new solutions | Evidence where it matters; adds one or two weeks |
> | Full pilot of the design | Critical solutions with new technology | Highest confidence; costly and slower |

<a id="sec-order-platform-design"></a>

## 1.6 Worked Example — The Infrastructure Design of the New Order Platform

**Context and constraints.** In year 1 the retailer replaced its online order service with a new order platform. The old service ran on virtual machines in the primary cloud. Online ordering was an important business service with an impact tolerance of 4 hours. The order database needed a recovery point of 5 minutes and a recovery time of 1 hour. The *Data Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery) (Backup, Restore and Disaster Recovery), sets these targets. The strategy set two EU regions of the primary provider, a landing zone and an enterprise network with hubs in colocation.

**Approach.** A cloud and network architect owned the infrastructure design. The design followed the working method: requirements, constraints, options with three spikes, views and records, then review.

<a id="tbl-1-1"></a>



Table 1.1: Steps of the retailer’s infrastructure design

| Step | Weeks | Output | Main finding |
|:---|:---|:---|:---|
| Requirements and constraints | 2 | Quality targets, load model, guardrails read | Peak load in December about four times the yearly average |
| Options and spikes | 2 | Three spikes: database failover, cluster startup, cross-region latency | Managed database failover took 2 to 4 minutes |
| Views and records | 1 | Six views, 31 decision records | Identity service in one region only |
| Reviews | 1 | Design authority approval with three conditions | Second-region recovery to be tested within six months of go-live |



**Decisions.** The order services ran on a managed Kubernetes service in three zones of the primary region (<a href="ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">Chapter 6</a>). The order database used a managed relational service with a standby in another zone and a replica in the second region (<a href="ch07-storage-and-stateful-workloads.md#sec-storage-and-state">Chapter 7</a>). Traffic entered through the enterprise’s content delivery and web protection service, then a regional load balancer (Chapters <a href="ch12-load-balancing.md#sec-traffic-management">12</a> and <a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">13</a>). Nine decisions became automated checks. <a href="#fig-1-6">Figure 1.6</a> shows the active region, the recovery region and the dependency found in review.



<a id="fig-1-6"></a>

![The order platform design: one region active, a second region for recovery. Dashed arrows: the failover path, and the dependency found in review with its fix](../../assets/diagrams/rendered/ch01-design.png)

*Figure 1.6: The order platform design: one region active, a second region for recovery. Dashed arrows: the failover path, and the dependency found in review with its fix*



**Failure scenario.** The resilience view showed that the platform signed customers in through an identity service running only in the primary region. A regional failure would have left the second region unable to accept logins. The design authority made a second-region identity deployment a condition for go-live. The third condition required a load test at the planned Black Friday volume before go-live (Chapters <a href="ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a> and <a href="ch17-performance-capacity-and-observability.md#sec-performance-capacity">17</a>).

**Outcome.** The order database moved in month 9 of year 1, and the web shop and APIs followed in month 10. The old virtual machines were switched off in month 11. The platform’s first regional failover test, in month 14, took 5 hours 40 minutes against the 4-hour tolerance. Three manual steps and an expired certificate caused the delay (<a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>). The design’s 31 records and six views became the model for the other three solution designs.

> [!NOTE]
>
> ### Review Checklist — Cloud and Network Architecture Foundations
>
> - □ Each large or critical solution has a named owner of its infrastructure design.
> - □ The design applies enterprise choices and raises exceptions where they do not fit.
> - □ Placement, network, traffic, resilience, security and cost views share one component list.
> - □ The design starts from the landing zone documentation and its guardrails.
> - □ Hard-to-reverse and contested decisions have records with options and consequences.
> - □ Decisions that can be tested are checked automatically.
> - □ Risky assumptions are tested with short spikes before the design commits.
> - □ Views and records are updated with changes and reviewed yearly.

*Developed as a case:* [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html).

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- The cloud and network architect owns the infrastructure design of a solution, between enterprise choices and engineering.
- Six views over one component list let each reviewer check the design in their own terms.
- The landing zone provides shared foundations; the solution design adds what is specific to it.
- Decision records capture hard-to-reverse choices with options and consequences, and many can become automated checks.
- A short, repeatable method from requirements to review makes designs comparable and keeps them true.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  Who owns the infrastructure design of your three most critical solutions?
2.  Which shared dependency of your solutions appears in no diagram today?
3.  How many of your recorded infrastructure decisions are checked automatically?
4.  What does your landing zone decide, and do solution teams know it?
5.  When did a design document last help during an incident?

<a id="sec_1_8"></a>

## 1.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): infrastructure in the solution architect’s view.
- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy): the enterprise choices that solution designs apply.
- <span data-source="nygard-2011-documenting-architecture-decisions">Michael Nygard</span>, “Documenting Architecture Decisions”: the short decision record.
- <span data-source="madr-contributors-markdown-architectural-decision">MADR</span>: a template for decision records in Markdown.
- <span data-source="brown-c4-model-visualising">The C4 model</span>: layered diagrams that share one set of elements.

---

← [The Cloud and Network Architect Role](../front-matter/cloud-network-architect-role.md) · [Contents](../../README.md) · [2. Infrastructure Requirements](ch02-infrastructure-requirements.md) →
