← [21. Multi-Cloud and Portable Solutions](ch21-multi-cloud-and-portable.md) · [Contents](../../README.md) · [23. Evolving Cloud Solutions](ch23-evolving-cloud-solutions.md) →

<a id="sec-documenting-infrastructure"></a>

# 22. Documenting Infrastructure Architecture

Infrastructure changes daily, through code, consoles and automation. Documents written once and left alone describe a system that no longer exists. This chapter describes views and diagrams for infrastructure and diagrams generated from code and accounts. It covers decision records, runbooks as architecture artefacts and ways of keeping documents true. It closes with how the retailer made one source for its network diagram.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Three diagrams of the same network disagree, and none matches the accounts.
> - An incident reveals that the design document described the intended system, not the real one.
> - New engineers cannot find why the infrastructure is the way it is.
> - Runbooks fail during incidents because steps no longer match the system.
> - Auditors or regulators ask for current architecture evidence.

> [!TIP]
>
> ### Key Takeaway
>
> Infrastructure documents are a small set of views, each for a defined audience, with decisions recorded where they are made. Diagrams of what exists are generated from code, accounts and inventories; diagrams of intent are drawn and compared with them. Runbooks are tested artefacts of the architecture. Documents live with the code, change in the same reviews and carry dates and owners.

<a id="sec-views-and-diagrams"></a>

## 22.1 Views and Diagrams for Infrastructure

Different readers need different pictures. This section describes the views that infrastructure architecture needs. <a href="#fig-22-1">Figure 22.1</a> matches each infrastructure view to its readers.



<a id="fig-22-1"></a>

![Infrastructure views for different readers](../../assets/diagrams/rendered/ch22-views.png)

*Figure 22.1: Infrastructure views for different readers*



<a id="sec_22_1_1"></a>

### 22.1.1 Views

**Definition.** A view is a representation of a system from the perspective of a specific set of concerns and readers.

**Purpose.** It gives each reader what they need without everything else.

**What it includes.** Readers and their concerns. A notation and level of detail per view. Consistent names across views. Links between views. A viewpoint sets the concerns, readers and notation; a view applies it to one system. The concepts follow <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span>.

**Why it is needed.** One diagram for everyone shows too much for executives and too little for engineers. Several focused views serve all readers.

<a id="sec_22_1_2"></a>

### 22.1.2 Placement and Context Views

**Definition.** Placement and context views show a solution’s place among users, providers and other systems, and where its parts run.

**Purpose.** They answer the first questions of any reviewer.

**What it includes.** Context: users, external systems, providers. Placement: accounts, regions, zones, clusters, managed services. Notation such as the <span data-source="brown-c4-model-visualising">C4 model</span> with deployment diagrams. Labels with technology and tier.

**Why it is needed.** Reviewers start by asking where things run and what they depend on. These views answer before the question is asked.

<a id="sec_22_1_3"></a>

### 22.1.3 Network and Traffic Views

**Definition.** Network and traffic views show connectivity and how requests travel: networks, segments, routes, entry points and paths to other locations.

**Purpose.** They support security, troubleshooting and change planning.

**What it includes.** Networks and address ranges (<a href="ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">Chapter 10</a>). Hubs and attachments. Entry points from the internet and partners. Private endpoints. Paths to colocation, sites and other providers. Main data flows with volumes (<a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a>). Traffic: balancers, gateways and failover paths (<a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>).

**Why it is needed.** Network problems are path problems. A view that shows paths, not only boxes, lets engineers reason about them.

<a id="sec_22_1_4"></a>

### 22.1.4 Resilience, Security and Cost Views

**Definition.** Resilience, security and cost views show how a solution survives failures, where its controls sit and what drives its spending.

**Purpose.** They make resilience, protection and cost reviewable.

**What it includes.** Failure domains and redundancy (<a href="ch15-availability-and-multi-zone.md#sec-availability-design">Chapter 15</a>). Recovery topology and replication (<a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>). Trust zones and entry controls. Identities and their permissions (<a href="ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a>). Keys and their locations. Cost drivers with expected volumes (<a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a>).

**Why it is needed.** Recovery, security and cost are hard to see in placement views. Their own views show what reviewers, auditors and finance look for.

<a id="sec_22_1_5"></a>

### 22.1.5 Diagram Conventions

**Definition.** Diagram conventions are the shared rules for shapes, colours, labels and layout across an enterprise’s diagrams.

**Purpose.** They make diagrams readable by anyone in the enterprise.

**What it includes.** A legend on every diagram. Generic shapes rather than provider icons for portable views. Names that match accounts and code. Dates and owners on each diagram. A small set of approved notations.

**Why it is needed.** A reader who has to learn a new notation for each diagram stops reading. Conventions make the second diagram easier than the first.

**Example.** The order platform’s design had six views: placement, network, traffic, resilience, security and cost (<a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>). Each of the six views used the conventions of this section.

> [!WARNING]
>
> ### Common Pitfall
>
> The diagram for everyone. A team draws one large diagram with every component, address and flow. Nobody can read it, so nobody updates it. Draw focused views for named readers.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which notation the enterprise uses for infrastructure views.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | A standard model with deployment diagrams and a shared legend | Most enterprises | Consistent; some training |
> | Provider icon sets | Single-provider teams | Familiar; poor for portable or multi-provider views |
> | Free-form per team | Early stages | No effort; inconsistent |

<a id="sec-generated-diagrams"></a>

## 22.2 Diagrams Generated from Code and Accounts

Hand-drawn diagrams drift. This section describes diagrams generated from sources that stay current. <a href="#fig-22-2">Figure 22.2</a> shows sources of truth feeding views of what exists.



<a id="fig-22-2"></a>

![Generated diagrams: sources of truth feed views of what exists](../../assets/diagrams/rendered/ch22-generated.png)

*Figure 22.2: Generated diagrams: sources of truth feed views of what exists*



<a id="sec_22_2_1"></a>

### 22.2.1 Diagrams as Code

**Definition.** <span data-term="diagrams-as-code">Diagrams as code</span> describe diagrams in text files that tools render, kept in version control.

**Purpose.** They make diagrams reviewable and easy to change.

**What it includes.** Text definitions of elements and relationships. Rendering in pipelines. Reviews with code changes. One model rendered as several views. History of changes.

**Why it is needed.** Diagrams as code change in the same pull request as the infrastructure. A reviewer sees both.

<a id="sec_22_2_2"></a>

### 22.2.2 Generating from Infrastructure Code

**Definition.** Generating from infrastructure code builds diagrams from the definitions that create the infrastructure.

**Purpose.** It shows what the code declares.

**What it includes.** Parsers for infrastructure code and state. Grouping by account, network and module. Filters for the readers’ concerns. Regeneration on each change.

**Why it is needed.** Code shows intent as deployed by pipelines. It misses manual changes and resources outside code.

<a id="sec_22_2_3"></a>

### 22.2.3 Generating from Accounts and Inventories

**Definition.** Generating from accounts and inventories builds diagrams from what actually exists in cloud accounts, sites and devices.

**Purpose.** It shows reality, including what code does not know.

**What it includes.** Cloud resource inventories and graphs. Flow logs for real connections. Site and device inventories for colocation and stores. Address management records. Regular collection.

**Why it is needed.** Inventory-based diagrams show the forgotten instance and the manual route. They are the check on every other source.

<a id="sec_22_2_4"></a>

### 22.2.4 Comparing Intent and Reality

**Definition.** Comparing intent and reality checks designed views and code against what accounts and inventories show.

**Purpose.** It finds drift before incidents do.

**What it includes.** Differences between code and accounts. Differences between design views and generated views. Reports to owners. Fixes in code or design. Trends in drift.

**Why it is needed.** Drift is normal; unknown drift is dangerous. A weekly comparison makes it known.

<a id="sec_22_2_5"></a>

### 22.2.5 Readable Generated Diagrams

**Definition.** Readable generated diagrams apply filters, grouping and layout so that generated views stay useful.

**Purpose.** It keeps generated diagrams from becoming unreadable maps of everything.

**What it includes.** Views per solution, region or concern. Grouping by account and network. Hiding of standard elements, such as default routes. Limits on elements per view. Manual layout hints where needed.

**Why it is needed.** A generated diagram of a whole estate has thousands of elements. Views filtered for a question are the ones people use.

<a id="tbl-22-1"></a>



Table 22.1: Market examples of diagram generators and inventories (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Diagrams as code | <span data-product="d2-lang">D2</span>, <span data-product="mermaid">Mermaid</span>, <span data-product="plantuml">PlantUML</span>, <span data-product="structurizr">Structurizr</span> | Notation, model support and rendering differ |
| Generators from infrastructure code | <span data-product="terravision">TerraVision</span> | Supported code languages, grouping and output formats differ |
| Generators from accounts | <span data-product="cloudcraft">Cloudcraft</span>, <span data-product="lucid-cloud-accelerator">Lucid Cloud Accelerator</span> | Supported providers, filters and update frequency differ |
| Inventories as sources | <span data-product="aws-config">AWS Config</span>, <span data-product="azure-resource-graph">Azure Resource Graph</span>, <span data-product="google-cloud-asset-inventory">Google Cloud Asset Inventory</span>, <span data-product="netbox">NetBox</span> | Coverage, query language and history differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** From year 2, the order platform’s placement view was generated from infrastructure code each week and compared with the account inventory.

> [!WARNING]
>
> ### Common Pitfall
>
> The generated wall chart. A team generates a diagram of every resource in 40 accounts. It has 2,500 elements and nobody can find anything. Generate views filtered for questions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the source for the network view of a solution.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Generated from accounts and inventories, with intent compared | Tier 1 solutions | Shows reality; tooling needed |
> | Generated from infrastructure code | Everything in code | Shows intent; misses drift |
> | Hand-drawn, reviewed quarterly | Small solutions | Simple; drifts between reviews |

<a id="sec-decision-records"></a>

## 22.3 Decision Records

Diagrams show what; decision records show why. This section describes how infrastructure decisions are recorded. <a href="#fig-22-3">Figure 22.3</a> shows the order platform’s decision records kept beside the code, with the superseded ones and the exceptions.



<a id="fig-22-3"></a>

![The order platform’s decision records beside the code: counts, superseded records and exceptions](../../assets/diagrams/rendered/ch22-records.png)

*Figure 22.3: The order platform’s decision records beside the code: counts, superseded records and exceptions*



<a id="sec_22_3_1"></a>

### 22.3.1 Architecture Decision Records

**Definition.** An <span data-term="architecture-decision-record">architecture decision record</span> documents one significant decision: its context, the options considered, the choice and its consequences.

**Purpose.** It preserves the reasons behind the architecture.

**What it includes.** The record that <a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a> describes, with its status: proposed, accepted, deprecated or superseded. Templates such as <span data-source="madr-contributors-markdown-architectural-decision">MADR</span>. Storage with the code or design.

**Why it is needed.** Engineers who join later see the result without the reasons. Records let them understand, and change, decisions safely.

<a id="sec_22_3_2"></a>

### 22.3.2 Which Infrastructure Decisions to Record

**Definition.** Which infrastructure decisions to record covers the choices significant enough to need a record.

**Purpose.** It keeps records useful rather than bureaucratic.

**What it includes.** Compute models and platforms. Regions, zones and recovery topologies. Network patterns and entry points. Data stores and replication. Identity and key choices. Exceptions to guardrails and reference designs.

**Why it is needed.** Recording every choice makes records noise. Recording choices that are hard to reverse or affect other teams keeps them valuable.

<a id="sec_22_3_3"></a>

### 22.3.3 Records for Exceptions

**Definition.** Records for exceptions document deviations from reference designs, guardrails or standards.

**Purpose.** They keep exceptions visible and reviewable.

**What it includes.** The rule and the deviation. The reason and compensating controls. Owner and end date. Review at expiry.

**Why it is needed.** Exceptions recorded as decisions are reviewed. Exceptions left in configuration are forgotten.

<a id="sec_22_3_4"></a>

### 22.3.4 Superseding Decisions

**Definition.** Superseding decisions replaces an old decision with a new one while keeping both.

**Purpose.** It preserves the history of how the architecture evolved.

**What it includes.** The supersession steps of <a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>. Migration consequences for infrastructure that still follows the old decision.

**Why it is needed.** A decision that was right in year 1 can be wrong in year 3. Superseding it openly shows that the change was considered.

<a id="sec_22_3_5"></a>

### 22.3.5 Decisions in Reviews

**Definition.** Decisions in reviews use records as inputs to design reviews and periodic architecture reviews.

**Purpose.** They focus reviews on choices rather than descriptions.

**What it includes.** Records listed in design documents. New records reviewed with designs. Records checked for review dates. Superseded records reviewed for migrations still pending (<a href="ch23-evolving-cloud-solutions.md#sec-evolving-solutions">Chapter 23</a>).

**Why it is needed.** Reviewers who read decisions ask better questions than reviewers who read diagrams.

**Example.** The order platform’s design began with 31 decision records (<a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>). By year 3 it had 58, of which nine superseded earlier ones.

> [!WARNING]
>
> ### Common Pitfall
>
> The decision in a chat. A team decides to use one zone for a batch component in a chat thread. A year later, during a zone incident, nobody knows it was deliberate. Record decisions where the design lives.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where infrastructure decision records are kept.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the solution’s repository, next to the code | Most teams | Reviewed with changes; per repository |
> | In a central architecture repository | Cross-solution decisions | One place to search; separate from code |
> | In a wiki | Non-technical readers | Easy to edit; drifts from code |

<a id="sec-runbooks"></a>

## 22.4 Runbooks as Architecture Artefacts

Runbooks turn designs into actions during failures. This section describes them as part of the architecture. <a href="#fig-22-4">Figure 22.4</a> links runbooks to the design, tests them and updates them after use.



<a id="fig-22-4"></a>

![Runbooks linked to design, tested and updated after each use](../../assets/diagrams/rendered/ch22-runbook.png)

*Figure 22.4: Runbooks linked to design, tested and updated after each use*



<a id="sec_22_4_1"></a>

### 22.4.1 Runbooks

**Definition.** A <span data-term="runbook">runbook</span> is a documented procedure for an operational task or failure, with steps, decisions and commands.

**Purpose.** It lets people act correctly under pressure.

**What it includes.** Trigger and symptoms. Steps with commands. Decision points and who decides. Expected results and checks. Rollback steps. Contacts. Links to dashboards.

**Why it is needed.** During an incident, people do not have time to work things out. A good runbook carries the thinking done in advance.

<a id="sec_22_4_2"></a>

### 22.4.2 Runbooks from Designs

**Definition.** Runbooks from designs derive procedures from the failure modes and recovery topologies the design defines.

**Purpose.** They keep procedures consistent with the architecture.

**What it includes.** One runbook per significant failure mode. Recovery runbooks for each scenario (<a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>). Links from design to runbooks and back. Updates when designs change.

**Why it is needed.** A design that defines a failover without a runbook leaves the hardest part to the incident.

<a id="sec_22_4_3"></a>

### 22.4.3 Commands over Prose

**Definition.** Commands over prose means runbooks contain the exact commands or automation to run, not descriptions.

**Purpose.** It reduces errors and time.

**What it includes.** Copyable commands. Scripts or automation for multi-step tasks. Parameters explained. Checks after each step. Automation that runs the runbook where safe.

**Why it is needed.** The retailer’s first regional failover had three manual steps described in prose (<a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>). Commands and automation shortened the next failovers.

<a id="sec_22_4_4"></a>

### 22.4.4 Testing Runbooks

**Definition.** Testing runbooks runs them in drills and game days to check that they work.

**Purpose.** It finds steps that no longer match the system.

**What it includes.** Drills on a schedule. Runbooks used in game days (<a href="ch15-availability-and-multi-zone.md#sec-availability-design">Chapter 15</a>). Results recorded. Steps fixed after each test. Owners who maintain them.

**Why it is needed.** Runbooks decay as systems change. Only use shows where.

<a id="sec_22_4_5"></a>

### 22.4.5 Runbooks and Agents

**Definition.** Runbooks and agents describe how structured runbooks can guide AI agents in diagnosis and remediation.

**Purpose.** They give agents designed procedures rather than open-ended freedom.

**What it includes.** Runbooks in structured formats. Steps mapped to designed actions (<a href="ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a>). Approvals at decision points. Logs of agent use of runbooks.

**Why it is needed.** An agent following a tested runbook through designed actions is safer than one improvising with broad permissions.

**Example.** The order platform had 17 runbooks in year 3, each linked from the design and owned by a team. Each was tested at least once a year.

> [!WARNING]
>
> ### Common Pitfall
>
> The runbook with screenshots. A runbook guides operators through console screens with screenshots. The console changed twice since, and operators get lost at 03:00. Use commands and automation.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how runbooks are maintained.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Owned per team, tested in drills, updated after use | Tier 1 solutions | Reliable; drill effort |
> | Reviewed yearly on paper | Lower tiers | Some upkeep; untested |
> | Written once | Never for critical tasks | No effort; decay |

<a id="sec-keeping-documents-true"></a>

## 22.5 Keeping Documents True

Documents are useful only while they are true. This section describes how to keep them so. <a href="#fig-22-5">Figure 22.5</a> keeps documents in the same repository and review, dated and checked.



<a id="fig-22-5"></a>

![Keeping documents true: same repository, same review, dated and checked](../../assets/diagrams/rendered/ch22-true.png)

*Figure 22.5: Keeping documents true: same repository, same review, dated and checked*



<a id="sec_22_5_1"></a>

### 22.5.1 Documents with the Code

**Definition.** Documents with the code keeps architecture documents in the same repository as the infrastructure code.

**Purpose.** It makes document changes part of normal changes.

**What it includes.** Design documents, views and decision records in the repository. Reviews that require document updates for significant changes. Rendering in the pipeline. Links from code to documents.

**Why it is needed.** Documents in a separate tool are updated when someone remembers. Documents in the repository are updated when reviewers ask.

<a id="sec_22_5_2"></a>

### 22.5.2 Dates and Owners

**Definition.** Dates and owners on documents show when each was last confirmed and who is responsible.

**Purpose.** They tell readers how far to trust a document.

**What it includes.** Last reviewed date. Owner name or team. Review interval. Warnings when documents are past their interval.

**Why it is needed.** A document without a date could be from last week or five years ago. A date lets readers judge.

<a id="sec_22_5_3"></a>

### 22.5.3 Checks in Pipelines

**Definition.** Checks in pipelines test documents automatically for broken links, missing sections and stale dates.

**Purpose.** They catch decay without manual effort.

**What it includes.** Link checks. Required sections for design documents. Checks that generated views are current. Warnings on stale review dates. Consistency of names with code.

**Why it is needed.** Simple automated checks catch most document decay. They are cheap to run on every change.

<a id="sec_22_5_4"></a>

### 22.5.4 Documentation as Evidence

**Definition.** Documentation as evidence uses current architecture documents to satisfy auditors and regulators.

**Purpose.** It turns documentation into a compliance asset.

**What it includes.** Current views and records for important services. Test results for recovery and failover. Change histories from repositories. Exports for auditors.

**Why it is needed.** Regulators ask for evidence of resilience and control. In the EU, <span data-source="eu-directive-2022-2555">NIS2</span> lists asset management among required risk measures. <span data-source="eu-regulation-2022-2554">DORA</span> requires financial entities to identify and map ICT assets and their interconnections. Current, versioned documents answer faster than documents assembled for the audit.

<a id="sec_22_5_5"></a>

### 22.5.5 The Smallest Useful Set

**Definition.** The smallest useful set is the minimum documentation a solution needs to be understood, operated and changed.

**Purpose.** It keeps documentation maintainable.

**What it includes.** A short design overview. Key views. Decision records. Runbooks. Quality targets and test results. Nothing that duplicates what code or generated views show.

**Why it is needed.** Every extra document is one more to keep true. A small set kept current beats a large set gone stale. The *Solutions Architecture Handbook*, [Chapter 5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch05-architecture-documentation.md#sec_ch_5) (Architecture Documentation), describes documentation for solutions.

**Example.** The retailer’s design template listed the required items for tier 1 solutions: an overview, all six infrastructure views of <a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a> (placement, network, traffic, resilience, security and cost), decision records, runbooks, quality targets and test results. Pipeline checks warned when a design had not been reviewed for a year.

> [!WARNING]
>
> ### Common Pitfall
>
> The document graveyard. A wiki holds 300 infrastructure pages, most last edited years ago. Engineers stop trusting any of them and ask colleagues instead. Keep a small set with dates and owners.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens when a design document passes its review date.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Warning in the pipeline and owner notified | Most solutions | Gentle pressure; may be ignored |
> | Block changes until reviewed | Tier 1 solutions with regulatory needs | Strong control; friction |
> | Nothing | Low tiers | No effort; decay |

<a id="sec-one-network-diagram"></a>

## 22.6 Worked Example — One Source for the Network Diagram

**Context and constraints.** In month 17, during the zone incident, operators used the network diagram to understand payment egress (<a href="ch15-availability-and-multi-zone.md#sec-availability-design">Chapter 15</a>). The diagram showed a NAT gateway in each zone. The design did not require a NAT gateway per zone; the account had one, in zone A (fixed in Chapter 15). Three network diagrams existed, drawn by the network, platform and security teams, and none matched the accounts.

**Approach.** The architect proposed one model fed by four sources, with views generated from it.

<a id="tbl-22-2"></a>



Table 22.2: Sources of the retailer’s one infrastructure model

| Source | Contribution |
|:---|:---|
| Infrastructure code | Intended networks, routes, gateways and endpoints |
| Cloud inventories | Actual resources in all accounts, including manual ones |
| Site and device inventory | Colocation fabrics, links and store network templates |
| Flow logs | Main flows and volumes for data path views |



**Decisions.** Views were generated per solution, region and concern. Differences between code and inventories went to owners weekly. <a href="#fig-22-6">Figure 22.6</a> shows the network diagram generated from one source and its unreadable first version.



<a id="fig-22-6"></a>

![One source for the network diagram. Dashed arrows: the unreadable first version and its fix](../../assets/diagrams/rendered/ch22-onediagram.png)

*Figure 22.6: One source for the network diagram. Dashed arrows: the unreadable first version and its fix*



**Failure scenario.** The first generated diagram showed the whole estate on one page, with about 1,800 elements, and nobody used it. It also left out the colocation hubs’ border devices, which were missing from the device inventory.

**Outcome.** The team defined twelve standard views, such as order platform network per region and paths to colocation. The border devices were added to the inventory. The first month’s drift report found seven differences between code and accounts, including two manual routes. The hand-drawn diagrams were retired, and the generated views became the reference in incidents and reviews.

> [!NOTE]
>
> ### Review Checklist — Documenting Infrastructure Architecture
>
> - □ Each solution has a small set of views for named readers.
> - □ Diagrams follow shared conventions with legends, dates and owners.
> - □ Views of what exists are generated from code, accounts and inventories.
> - □ Intent and reality are compared regularly, and drift goes to owners.
> - □ Significant infrastructure decisions and exceptions have decision records.
> - □ Runbooks use commands, link to the design and are tested in drills.
> - □ Documents live with the code and change in the same reviews.
> - □ Pipeline checks warn on broken links and stale review dates.

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- Focused views for named readers beat one diagram for everyone.
- Generate views of what exists from code, accounts and inventories; compare them with intent.
- Decision records keep the reasons behind infrastructure choices.
- Runbooks are tested architecture artefacts, written as commands.
- Keep a small set of documents with the code, dated and checked.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  How many diagrams of your main network exist, and which one is true?
2.  Could you generate a view of a solution’s network from your accounts today?
3.  Where are your infrastructure decisions recorded?
4.  When were your runbooks last used in a drill?
5.  How do readers know when a design document was last confirmed?

<a id="sec_22_8"></a>

## 22.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 5](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch05-architecture-documentation.md#sec_ch_5) (Architecture Documentation): documenting solutions.
- <span data-source="iso-iec-ieee-42010">ISO/IEC/IEEE 42010</span>: architecture description.
- <span data-source="brown-c4-model-visualising">C4 model</span>: views at several levels of detail.
- <span data-source="madr-contributors-markdown-architectural-decision">MADR</span>: decision record template.

---

← [21. Multi-Cloud and Portable Solutions](ch21-multi-cloud-and-portable.md) · [Contents](../../README.md) · [23. Evolving Cloud Solutions](ch23-evolving-cloud-solutions.md) →
