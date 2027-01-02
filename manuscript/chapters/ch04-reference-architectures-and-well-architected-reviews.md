← [3. Cloud Service Models and Building Blocks](ch03-cloud-service-models-and-building-blocks.md) · [Contents](../../README.md) · [5. Choosing Compute](ch05-choosing-compute.md) →

<a id="sec-reference-and-reviews"></a>

# 4. Reference Architectures and Well-Architected Reviews

Most infrastructure designs solve problems that someone has solved before. Reference architectures capture those solutions, and well-architected reviews check designs against known good practice. This chapter describes reference architectures and the well-architected frameworks of the main providers. It explains how to run a review, how to turn design rules into automated fitness functions and how to turn findings into improvements. It closes with a review of the retailer’s checkout platform.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Teams design similar solutions in different ways and repeat the same mistakes.
> - A critical solution has never been reviewed since it went live.
> - Reviews produce long lists of findings that nobody acts on.
> - Design rules exist on paper but drift in the deployed infrastructure.
> - The enterprise wants a consistent way to compare solution designs.

> [!TIP]
>
> ### Key Takeaway
>
> Reference architectures give teams a proven starting point with reasons already worked out. Well-architected frameworks provide a structured set of questions across reliability, security, cost, performance, operations and sustainability. Reviews are useful when findings are ranked, owned and tracked. Fitness functions turn the most important rules into automated checks that run continuously.

<a id="sec-reference-architectures"></a>

## 4.1 Reference Architectures

A reference architecture describes a proven design for a class of solutions. This section describes their kinds, contents and use. <a href="#fig-4-1">Figure 4.1</a> orders the kinds of reference architecture, from provider guidance to the enterprise’s own.



<a id="fig-4-1"></a>

![Kinds of reference architecture, from provider guidance to the enterprise’s own designs](../../assets/diagrams/rendered/ch04-refs.png)

*Figure 4.1: Kinds of reference architecture, from provider guidance to the enterprise’s own designs*



<a id="sec_4_1_1"></a>

### 4.1.1 Kinds of Reference Architecture

**Definition.** A <span data-term="reference-architecture">reference architecture</span> is a documented design for a class of solutions, with its components, connections and reasons.

**Purpose.** It lets teams start from a design that has worked before.

**What it includes.** Provider reference architectures, published for common workloads. Industry and community patterns, such as those for event-driven systems or data platforms. The enterprise’s own reference designs, built from its standards and landing zone. Example implementations in code.

**Why it is needed.** Provider references assume the provider’s services and an ideal environment. Enterprise references adapt them to the landing zone, network and standards the enterprise actually runs.

<a id="sec_4_1_2"></a>

### 4.1.2 Contents of a Reference Design

**Definition.** The contents of a reference design are the parts it must hold to be useful to a solution team.

**Purpose.** They make a reference usable rather than decorative.

**What it includes.** The class of solution it fits and does not fit. Views: placement, network, traffic and resilience. Default service choices and sizes. Quality targets it meets. Decision records for its main choices. Code modules that deploy it. A named owner and a version.

**Why it is needed.** A reference diagram without reasons invites blind copying. Reasons let teams see when their solution differs enough to change the design.

<a id="sec_4_1_3"></a>

### 4.1.3 Enterprise Reference Designs

**Definition.** Enterprise reference designs are reference architectures maintained by the enterprise for its most common solution types.

**Purpose.** They make the standard way the easy way.

**What it includes.** A small set, such as a web service, an event-driven integration, a batch data pipeline and an edge workload. Alignment with the landing zone and standards catalogue. Code templates or modules. Regular updates as services and standards change. A route for teams to propose changes.

**Why it is needed.** Four or five good reference designs cover most solutions. A long catalogue of weak ones is ignored.

<a id="sec_4_1_4"></a>

### 4.1.4 Using a Reference Design

**Definition.** Using a reference design is starting a solution from a reference and recording where the solution departs from it.

**Purpose.** It speeds design and makes differences visible to reviewers.

**What it includes.** Selection of the closest reference. A list of differences, each with a reason. Decision records for significant differences. Feedback to the reference owner when many solutions make the same change.

**Why it is needed.** Reviewers can focus on differences rather than the whole design. A solution that matches its reference in most respects needs a much shorter review.

<a id="sec_4_1_5"></a>

### 4.1.5 Keeping References Current

**Definition.** Keeping references current means updating reference designs when services, standards or lessons change.

**Purpose.** It stops references from teaching outdated practice.

**What it includes.** A version and change log. Reviews at least yearly and after major incidents. Retirement of references that no longer fit. Notices to solution teams when a reference changes in ways that matter.

**Why it is needed.** An outdated reference spreads its flaws to every new solution. A reference without an owner is worse than none.

**Example.** In year 1 the retailer’s platform teams published four enterprise reference designs: web service, event-driven integration, batch data pipeline and store edge workload. Each had views, decision records and deployable modules. By year 3, 70 % of new solutions started from one of them.

> [!WARNING]
>
> ### Common Pitfall
>
> The copied provider diagram. A team copies a provider’s reference architecture for a web application. It uses services outside the enterprise’s allowed list and a network layout that conflicts with the landing zone. Adapt references to the enterprise before teams use them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how many enterprise reference designs to maintain.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Four to six covering common solution types | Most enterprises with recurring solution patterns | Broad coverage with manageable upkeep |
> | One per platform | Platforms already define standard paths | Aligned with platform teams; may leave gaps between platforms |
> | Many, one per technology | Very diverse estates | Detailed guidance; hard to keep current |

<a id="sec-well-architected-frameworks"></a>

## 4.2 The Well-Architected Frameworks

The large cloud providers publish frameworks of questions and practices for good cloud designs. This section describes what they share and how to use them. <a href="#fig-4-2">Figure 4.2</a> shows the pillars the well-architected frameworks share.



<a id="fig-4-2"></a>

![Pillars common to the well-architected frameworks, each with questions and practices](../../assets/diagrams/rendered/ch04-pillars.png)

*Figure 4.2: Pillars common to the well-architected frameworks, each with questions and practices*



<a id="sec_4_2_1"></a>

### 4.2.1 What the Frameworks Are

**Definition.** A <span data-term="well-architected-framework">well-architected framework</span> is a provider’s structured guide of design principles, questions and practices for building good cloud solutions.

**Purpose.** It gives designers and reviewers a shared checklist grounded in common failures.

**What it includes.** Pillars, each with principles and questions. Practices and anti-patterns. Lenses for specific workloads, such as machine learning or financial services. Review tools that record answers and findings. Updates as services change.

**Why it is needed.** The frameworks overlap heavily, because good design does not depend much on the provider. Their questions are a useful baseline for any review.

<a id="sec_4_2_2"></a>

### 4.2.2 The Pillars

**Definition.** The pillars are the quality areas that a framework organizes its guidance around.

**Purpose.** They make sure reviews cover more than the area a team cares about most.

**What it includes.** Reliability: failures, recovery and redundancy. Security: identity, data protection and detection. Cost: spending and efficiency. Performance: sizing, scaling and latency. Operational excellence: deployment, monitoring and response. Sustainability: resource and energy use. Pillar names and counts differ slightly between providers.

**Why it is needed.** Teams tend to review only reliability and security. Cost, operations and sustainability findings are often the cheapest to fix and the most often missed.

<a id="sec_4_2_3"></a>

### 4.2.3 Provider Frameworks

**Definition.** Provider frameworks are the well-architected guides published by each major cloud provider.

**Purpose.** They supply the questions and practices a review uses.

**What it includes.** The <span data-source="aws-well-architected-framework">AWS Well-Architected Framework</span>. The <span data-source="azure-well-architected-framework">Azure Well-Architected Framework</span>. The <span data-source="google-cloud-well-architected">Google Cloud Well-Architected Framework</span>. Workload lenses, such as the AI lenses that each provider publishes. Provider tools to record reviews.

**Why it is needed.** Use the framework of the provider that hosts the solution, because its practices name the services in use. For multi-provider solutions, use one framework as the base and add questions from the others.

<a id="sec_4_2_4"></a>

### 4.2.4 Lenses and Workload Guidance

**Definition.** Lenses and workload guidance are framework extensions for particular kinds of workloads, such as AI, data, serverless or regulated industries.

**Purpose.** They add questions that a general review misses.

**What it includes.** Lenses for machine learning and generative AI, such as the <span data-source="amazon-web-services-2025-aws-well-architected">AWS Well-Architected Generative AI Lens</span>. Lenses for serverless, containers and analytics. Industry lenses for finance, health or government. The enterprise’s own additions, such as questions on its landing zone and standards.

**Why it is needed.** A general review of an AI workload misses accelerator capacity, model access and evaluation questions. The lens covers them.

<a id="sec_4_2_5"></a>

### 4.2.5 Limits of the Frameworks

**Definition.** The limits of the frameworks are the areas they cover poorly or not at all.

**Purpose.** They show where the enterprise must add its own questions.

**What it includes.** Hybrid and edge parts of a solution. Enterprise network links to colocation and sites. Exit and portability. The enterprise’s own standards and exceptions. Organizational questions, such as who runs what at night.

**Why it is needed.** Frameworks assume the solution lives entirely in one provider. Most enterprise solutions do not, so reviews need enterprise questions as well.

**Example.** The retailer used its primary provider’s framework as the base and added 18 enterprise questions. They covered landing zone use, the enterprise network, store and colocation dependencies, exit plans and the standards catalogue.

> [!WARNING]
>
> ### Common Pitfall
>
> Reviewing one pillar only. A team reviews its platform for security and reliability. Nobody asks about cost, and the platform pays for idle recovery capacity at full size. Cover every pillar, even briefly.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which framework to use for solution reviews.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The hosting provider’s framework plus enterprise questions | Solutions mostly on one provider | Specific practices; needs an enterprise question set |
> | A neutral question set built by the enterprise | Many solutions span providers and places | Consistent across providers; more work to maintain |
> | The provider’s framework only | Small estates on one provider | Least effort; misses hybrid and enterprise concerns |

<a id="sec-running-a-review"></a>

## 4.3 Running a Well-Architected Review

A review is worth the findings it produces and the fixes that follow. This section describes how to run one efficiently. <a href="#fig-4-3">Figure 4.3</a> follows a review from scope to ranked findings with owners.



<a id="fig-4-3"></a>

![A well-architected review from scope to ranked, owned findings](../../assets/diagrams/rendered/ch04-review.png)

*Figure 4.3: A well-architected review from scope to ranked, owned findings*



<a id="sec_4_3_1"></a>

### 4.3.1 When to Review

**Definition.** When to review is the set of moments at which a solution receives a well-architected review.

**Purpose.** It catches problems at the cheapest points to fix them.

**What it includes.** Before go-live of a new solution. After major changes, such as a new region or database. Yearly for important services. After incidents that reveal design weaknesses. Before a solution’s load is expected to change sharply.

**Why it is needed.** Reviews before go-live find design issues; yearly reviews find drift and outdated choices. Important services need both.

<a id="sec_4_3_2"></a>

### 4.3.2 Preparing a Review

**Definition.** Preparing a review is gathering the scope, quality targets and evidence before the workshop.

**Purpose.** It makes the workshop a discussion of findings rather than a search for facts.

**What it includes.** Scope: which components and places. Quality targets from the requirements (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>). Views and decision records. Data: costs, incidents, test results and policy findings. Participants: architect, engineers, operations, security.

**Why it is needed.** A review without evidence becomes opinions. Sending views and data a week ahead halves the workshop time.

<a id="sec_4_3_3"></a>

### 4.3.3 The Review Workshop

**Definition.** The review workshop is a session in which the team answers the framework’s questions with evidence and records findings.

**Purpose.** It brings the people who know the solution together with structured questions.

**What it includes.** A facilitator from outside the team. Questions by pillar, skipping those that do not apply. Evidence for each answer. Findings recorded as they arise. A time limit, such as half a day for a moderate solution.

**Why it is needed.** An outside facilitator asks the questions a team avoids. A team reviewing itself tends to explain away its weak spots.

<a id="sec_4_3_4"></a>

### 4.3.4 Rating Findings

**Definition.** Rating findings is assigning each finding a risk level based on its likelihood and impact.

**Purpose.** It focuses effort on the findings that matter most.

**What it includes.** Levels such as high, medium and low. Impact on quality targets and business services. Likelihood based on evidence, such as incidents or tests. Effort to fix. A short list of high risks.

**Why it is needed.** Unranked findings lists look complete and lead nowhere. Five high-risk findings with owners achieve more than fifty unranked ones.

<a id="sec_4_3_5"></a>

### 4.3.5 Review Outputs

**Definition.** Review outputs are the documents and records a review produces.

**Purpose.** They carry findings into work.

**What it includes.** A one-page summary with high risks. A findings list with ratings, owners and due dates. Updates to decision records and views. Questions for the reference design owner or the landing zone team. A date for the next review.

**Why it is needed.** The summary is what managers read. It must state which high risks remain and when they will be fixed.

**Example.** The retailer reviewed its 23 important-service applications yearly from year 2. A review of a moderate solution took one half-day workshop and about four hours of preparation.

> [!WARNING]
>
> ### Common Pitfall
>
> Self-review with friendly questions. A team facilitates its own review and rates every finding low. The first regional failure proves one of them high. Use an outside facilitator.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who facilitates well-architected reviews.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | A central architecture team | Many reviews across the enterprise | Consistent and independent; central team can become a bottleneck |
> | Peer architects from other solutions | Skilled architects across teams | Independent and spreads knowledge; quality varies |
> | The provider’s or a partner’s architects | Few internal reviewers or a need for outside views | Expert and independent; cost and less enterprise context |

<a id="sec-fitness-functions"></a>

## 4.4 Architecture Fitness Functions for Infrastructure

Reviews check a design at a moment. Fitness functions check it all the time. This section describes how to write and run them for infrastructure. <a href="#fig-4-4">Figure 4.4</a> turns design rules into automated checks with owners and thresholds.



<a id="fig-4-4"></a>

![Fitness functions: design rules become automated checks with owners and thresholds](../../assets/diagrams/rendered/ch04-fitness.png)

*Figure 4.4: Fitness functions: design rules become automated checks with owners and thresholds*



<a id="sec_4_4_1"></a>

### 4.4.1 What a Fitness Function Is

**Definition.** An <span data-term="architecture-fitness-function">architecture fitness function</span> is an automated check that measures how well a system meets a chosen architectural characteristic.

**Purpose.** It keeps design rules true after the review ends.

**What it includes.** The rule it checks, such as three zones for production clusters. The measurement, from code, accounts or monitoring. A threshold. An owner. A mode: block a change, warn, or report. The idea comes from *<span data-source="ford-2022-building-evolutionary-architectures">Building Evolutionary Architectures</span>*.

**Why it is needed.** Infrastructure suits fitness functions well, because its configuration can be read by machines. Most design rules on placement, exposure and redundancy can be checked automatically.

<a id="sec_4_4_2"></a>

### 4.4.2 Structural Fitness Functions

**Definition.** Structural fitness functions check how infrastructure is built and configured.

**Purpose.** They detect drift from design rules in code and in accounts.

**What it includes.** Zones and regions used by each component. Public endpoints and their approval. Encryption settings. Approved services and versions. Network paths allowed between zones. Tags and owners.

**Why it is needed.** Structural checks run in pipelines before changes and against accounts after. Both are needed, because changes outside pipelines happen.

<a id="sec_4_4_3"></a>

### 4.4.3 Operational Fitness Functions

**Definition.** Operational fitness functions check how infrastructure behaves while running.

**Purpose.** They measure quality targets directly rather than through configuration.

**What it includes.** Availability and latency against targets. Failover time in tests. Restore time from backups. Cost per unit against target. Capacity against headroom. Quota usage against limits.

**Why it is needed.** A design can be configured correctly and still miss its targets. Operational checks show whether the configuration works.

<a id="sec_4_4_4"></a>

### 4.4.4 Blocking, Warning and Reporting

**Definition.** Blocking, warning and reporting are the modes in which a fitness function acts on a violation.

**Purpose.** They match the response to the risk.

**What it includes.** Block: the change cannot proceed, used for critical rules such as no public databases. Warn: the change proceeds and the owner is notified. Report: violations appear in a regular report. A route to exceptions with expiry dates.

**Why it is needed.** Blocking everything stops delivery and drives teams around the checks. Start with reports, move the critical rules to blocking once teams trust them.

<a id="sec_4_4_5"></a>

### 4.4.5 Fitness Functions from Decisions and Reviews

**Definition.** Fitness functions from decisions and reviews are checks derived from decision records and review findings.

**Purpose.** They link architecture documents to running checks.

**What it includes.** One check per testable decision (<a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>). Checks added when a review finds drift. A link from each check to its decision or finding. Removal when the decision is superseded.

**Why it is needed.** When a decision is checked automatically, its record stays relevant. When it is not, the record becomes history that nobody reads.

**Example.** By year 2 the retailer ran 41 infrastructure fitness functions across its platforms. Eight blocked changes, 19 warned owners and 14 fed a weekly report.

> [!WARNING]
>
> ### Common Pitfall
>
> Checks nobody owns. A team adds 60 checks in one month. Violations pile up in a report without owners, and teams learn to ignore it. Give every check an owner and a threshold.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when a fitness function should block changes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Only for critical security and resilience rules | Most teams, early in adoption | Low friction; most drift only reported |
> | For every rule with high confidence | Mature teams with reliable checks | Strong control; risk of blocked delivery from false positives |
> | Never; report only | Teams new to automated checks | No friction; drift may persist |

<a id="sec-findings-to-improvements"></a>

## 4.5 From Findings to Improvements

Findings matter only when they lead to changes. This section describes how to turn review and fitness findings into improvements. <a href="#fig-4-5">Figure 4.5</a> shows findings ranked, planned, fixed, verified and shared.



<a id="fig-4-5"></a>

![From findings to improvements: rank, plan, fix, verify and share](../../assets/diagrams/rendered/ch04-improve.png)

*Figure 4.5: From findings to improvements: rank, plan, fix, verify and share*



<a id="sec_4_5_1"></a>

### 4.5.1 A Findings Backlog

**Definition.** A findings backlog is the list of open review and fitness findings for a solution, ranked and owned.

**Purpose.** It keeps findings visible next to other work.

**What it includes.** Findings in the team’s normal work tracker, not in a separate document. Risk rating, owner and due date. Links to the review or check. Status visible to managers.

**Why it is needed.** Findings kept in review documents are forgotten. Findings in the backlog compete with features and get scheduled.

<a id="sec_4_5_2"></a>

### 4.5.2 Capacity for Improvements

**Definition.** Capacity for improvements is the share of team time reserved for fixing findings and reducing risk.

**Purpose.** It stops improvements from losing every priority contest.

**What it includes.** A fixed share of each planning period, such as 15 %. Priority for high-risk findings over features. Agreement with product owners. Tracking of how much capacity was actually used.

**Why it is needed.** Without reserved capacity, findings wait until an incident forces them. Incidents cost more than the reserved time would have.

<a id="sec_4_5_3"></a>

### 4.5.3 Verifying Fixes

**Definition.** Verifying fixes is checking that a finding has been resolved by a test, a fitness function or evidence.

**Purpose.** It prevents findings from being closed on intent.

**What it includes.** A test result, such as a failover within target. A fitness function that now passes. A configuration report. Review of the evidence by someone other than the fixer.

**Why it is needed.** “Done” without evidence often means “planned”. Requiring evidence keeps the backlog honest.

<a id="sec_4_5_4"></a>

### 4.5.4 Accepting Risk

**Definition.** Accepting risk is the decision to leave a finding unfixed, with an owner who accepts the consequences.

**Purpose.** It makes unfixed risks explicit decisions rather than neglect.

**What it includes.** A written acceptance with reasons. An owner at the right level for the risk. An expiry date for reconsideration. Compensating measures, when available.

**Why it is needed.** Some findings cost more to fix than the risk they carry. Accepting them openly is better than leaving them in a backlog forever.

<a id="sec_4_5_5"></a>

### 4.5.5 Sharing Lessons

**Definition.** Sharing lessons is passing findings that apply beyond one solution to reference owners, platform teams and other architects.

**Purpose.** It improves the starting point for future solutions.

**What it includes.** Findings that trace to a reference design or the landing zone. Changes proposed to those owners. A short note to other architects. Patterns of findings across reviews, reported yearly.

**Why it is needed.** When three reviews find the same issue, the cause is upstream. Fix the reference or the platform once instead of every solution separately.

**Example.** The retailer’s yearly review report showed that 9 of 23 reviews in year 2 found missing restore tests for managed databases. The platform team added restore testing to the database module, and the finding disappeared from year 3 reviews.

> [!WARNING]
>
> ### Common Pitfall
>
> The perpetual backlog. A review finds a single-zone dependency rated high. It stays in the backlog for 14 months behind features. A zone failure causes the outage the review predicted. Reserve capacity for high risks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to handle high-risk findings that compete with feature work.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Fix before new features | High risk to important services | Risk falls fast; feature delays |
> | Reserved capacity share each period | Steady flow of findings | Predictable; high risks may wait one period |
> | Formal risk acceptance with expiry | Fix costs more than the risk | Honest decision; risk remains |

<a id="sec-reviewing-checkout"></a>

## 4.6 Worked Example — Reviewing the Checkout Platform

**Context and constraints.** In month 19 the retailer reviewed its checkout platform, part of the order platform built in year 1 (<a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>). Checkout handled about 38,000 orders a day and 190,000 on Black Friday (the *Data Architecture Handbook*, [Chapter 3](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores) (Choosing Data Stores)). It supported online ordering, with a 4-hour impact tolerance.

**Approach.** A peer architect from the data platform facilitated. The review used the primary provider’s framework, its serverless lens for the notification component and the 18 enterprise questions. Evidence went to participants a week ahead: six views, 31 decision records, eight months of incidents since go-live and cost data.

<a id="tbl-4-1"></a>



Table 4.1: Findings of the retailer’s architecture review by pillar

| Pillar | Findings | High | Example of a high finding |
|:---|:---|:---|:---|
| Reliability | 6 | 2 | Payment provider callback endpoint in one zone, missed by the month 17 trace because it is inbound |
| Security | 4 | 1 | Two workload roles with write access to all order tables |
| Cost | 5 | 0 | Recovery cluster kept at full production capacity since go-live |
| Performance | 3 | 0 | Database queries per checkout grew from 6 to 11 |
| Operations | 4 | 1 | Failover runbook steps not automated |
| Sustainability | 2 | 0 | Batch reports run at peak grid intensity hours |



**Decisions.** The four high findings were scheduled before the next peak season. Three became fitness functions: zone spread of every endpoint, role scope per table and automated failover steps. The cost finding led to a standby cluster with a third of the primary’s nodes, scaled up on failover. <a href="#fig-4-6">Figure 4.6</a> gives the checkout review’s counts and the finding left open.



<a id="fig-4-6"></a>

![Reviewing checkout: 24 findings, 4 high, 3 new fitness functions. Dashed arrows: the finding left open and its consequence](../../assets/diagrams/rendered/ch04-checkout.png)

*Figure 4.6: Reviewing checkout: 24 findings, 4 high, 3 new fitness functions. Dashed arrows: the finding left open and its consequence*



**Failure scenario.** The growth in database queries per checkout was rated medium and left for the next year. In December the checkout database step took 380 ms at peak, against its 150 ms budget, and checkout latency rose to 1.4 seconds. The query work was moved forward, and query count per checkout became an operational fitness function.

**Outcome.** All four high findings were fixed and verified before the next peak. The smaller standby cluster cut checkout’s recovery capacity cost by about half. The review template, with its 18 enterprise questions, became standard for all important-service applications.

> [!NOTE]
>
> ### Review Checklist — Reference Architectures and Well-Architected Reviews
>
> - □ Enterprise reference designs exist for the most common solution types, with owners.
> - □ Solutions record their differences from the reference they started from.
> - □ Reviews cover every pillar, with enterprise questions for hybrid, network and exit concerns.
> - □ Reviews use evidence and an outside facilitator.
> - □ Findings are rated, owned, scheduled and verified with evidence.
> - □ Testable design rules run as fitness functions with owners and modes.
> - □ Unfixed risks are accepted openly with an expiry date.
> - □ Findings that recur across reviews are fixed upstream in references or platforms.

*Developed as a case:* [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html).

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- Reference architectures give teams a proven starting point; enterprise references adapt provider guidance to the landing zone and standards.
- Well-architected frameworks give reviews a shared set of questions across six pillars, to which enterprises add their own.
- Reviews produce value through ranked, owned and verified findings.
- Fitness functions keep design rules true between reviews.
- Recurring findings point to fixes in references and platforms.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  Which of your solutions started from a reference design, and which differences were recorded?
2.  When were your important services last reviewed, and by whom?
3.  How many of your open high-risk findings are older than six months?
4.  Which of your design rules are checked automatically?
5.  Which findings recur across your reviews, and who owns their upstream fix?

<a id="sec_4_8"></a>

## 4.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 6](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch06-architecture-evaluation.md#sec_ch_6) (Architecture Evaluation): methods for evaluating designs.
- <span data-source="aws-well-architected-framework">AWS Well-Architected Framework</span>: pillars, questions and lenses.
- <span data-source="azure-well-architected-framework">Azure Well-Architected Framework</span>: pillars and workload guidance.
- <span data-source="google-cloud-well-architected">Google Cloud Well-Architected Framework</span>: pillars and perspectives.
- *<span data-source="ford-2022-building-evolutionary-architectures">Building Evolutionary Architectures</span>*: fitness functions.

---

← [3. Cloud Service Models and Building Blocks](ch03-cloud-service-models-and-building-blocks.md) · [Contents](../../README.md) · [5. Choosing Compute](ch05-choosing-compute.md) →
