← [19. Identity, Access and Security by Design](ch19-identity-access-and-security.md) · [Contents](../../README.md) · [21. Multi-Cloud and Portable Solutions](ch21-multi-cloud-and-portable.md) →

<a id="sec-workload-migration"></a>

# 20. Migrating Workloads

The enterprise migration programme decides which applications move, in which waves and with what disposition. Each move is still a solution design problem: how the application changes, how its data moves, how traffic switches and how to go back if the switch fails. This chapter describes migration patterns, cutover and rollback, and migrating data without downtime. It covers migrating networks and DNS, and migration readiness. It closes with the night cutover of the retailer’s replenishment database.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An application is assigned to a migration wave and needs a design for its move.
> - A cutover must happen in a short window with stores, warehouses or partners depending on the system.
> - A database of terabytes must move with minutes of downtime or none.
> - Systems refer to each other by addresses and names that will change.
> - Nobody has written down how to go back if the cutover fails.

> [!TIP]
>
> ### Key Takeaway
>
> Each migration chooses a pattern per component, from rehost to replace, and moves data by continuous replication rather than a long copy. Cutover is a rehearsed runbook with a point of no return and a tested way back. Names, addresses and hidden callers are found before cutover, from flows rather than documents. Readiness is checked against explicit criteria before the window opens.

<a id="sec-migration-patterns"></a>

## 20.1 Migration Patterns

Applications move in different ways. This section describes the patterns and what each means for the design. <a href="#fig-20-1">Figure 20.1</a> orders the migration patterns from least to most change.



<a id="fig-20-1"></a>

![Migration patterns from least to most change](../../assets/diagrams/rendered/ch20-patterns.png)

*Figure 20.1: Migration patterns from least to most change*



<a id="sec_20_1_1"></a>

### 20.1.1 Rehost

**Definition.** To <span data-term="rehost">rehost</span> is to move an application to new infrastructure with no or minimal changes.

**Purpose.** It moves applications quickly when time matters more than optimization.

**What it includes.** Virtual machine replication tools. The same operating system and middleware. Network and identity adjustments. Licences checked for the new platform. A plan to optimize later, if any.

**Why it is needed.** Rehosting is fast and low risk for the application. It also moves inefficiencies and keeps operating costs high, so it suits applications with short remaining lives or tight deadlines.

<a id="sec_20_1_2"></a>

### 20.1.2 Replatform

**Definition.** To <span data-term="replatform">replatform</span> is to move an application with targeted changes that use managed services, such as a managed database or containers.

**Purpose.** It gains the main operational benefits of the cloud without rewriting the application.

**What it includes.** Databases moved to managed engines. Applications packaged in containers. Configuration and secrets externalized. Tests for behaviour changes. Performance checks on the new services.

**Why it is needed.** Replatforming removes much of the operational work of databases and servers. It needs more testing than rehosting, because the platform behaves differently.

<a id="sec_20_1_3"></a>

### 20.1.3 Refactor

**Definition.** To refactor in migration is to redesign an application’s architecture as part of its move.

**Purpose.** It addresses problems that the old architecture cannot solve.

**What it includes.** Decomposition of parts into services. Event-driven integration. New data models. Incremental replacement, with the old system serving until each part is ready.

**Why it is needed.** Refactoring takes longer and carries more risk. It is justified where the application is strategic and its current design limits the business.

<a id="sec_20_1_4"></a>

### 20.1.4 Replace and Retire

**Definition.** Replace and retire means moving users to a SaaS or existing system, or switching an application off.

**Purpose.** It removes applications from the estate instead of moving them.

**What it includes.** Data migration to the new system or archive. Integrations rebuilt. Users trained. Decommissioning of the old system and its infrastructure. Records retained as required.

**Why it is needed.** The cheapest migration is the one that does not happen. Each wave should look for applications to retire.

<a id="sec_20_1_5"></a>

### 20.1.5 Patterns per Component

**Definition.** Patterns per component assign a migration pattern to each part of an application rather than one to the whole.

**Purpose.** It moves the most valuable parts further and the rest faster.

**What it includes.** Databases replatformed while the application is rehosted. One module refactored while others move unchanged. Reports replaced by the data platform. A dependency order for the moves.

**Why it is needed.** A whole application in one pattern either moves too slowly or changes too little. Component choices balance speed and value.

**Example.** The retailer’s wave 3 moved 46 applications (the *Enterprise Cloud Strategy Handbook*, <a href="ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">Chapter 9</a> (Migration and Modernization Portfolio)). The replenishment group replatformed its database to a managed engine and rehosted its calculation servers.

> [!WARNING]
>
> ### Common Pitfall
>
> Rehost and forget. An application is rehosted for speed with a plan to replatform within a year. Three years later it still runs on the same large virtual machines with manual patching. Put the follow-up in the plan with a date and an owner.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the migration pattern for a database behind a rehosted application.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Replatform to a managed engine | Supported engine, moderate change | Less operations; testing needed |
> | Rehost on virtual machines | Unsupported engine or licence ties | Fast; operations unchanged |
> | Refactor into the data platform | Reporting database | Removes a system; integration work |

<a id="sec-cutover-and-rollback"></a>

## 20.2 Cutover and Rollback

The cutover is the moment users switch to the new system. This section describes how to plan it and how to go back. <a href="#fig-20-2">Figure 20.2</a> sets out the runbook steps and the point of no return.



<a id="fig-20-2"></a>

![Cutover runbook: freeze, sync, switch, verify, with a point of no return](../../assets/diagrams/rendered/ch20-cutover.png)

*Figure 20.2: Cutover runbook: freeze, sync, switch, verify, with a point of no return*



<a id="sec_20_2_1"></a>

### 20.2.1 Cutover

**Definition.** A <span data-term="cut-over">cut-over</span> is the planned switch of users, traffic and data from an old system to a new one.

**Purpose.** It ends the migration of a component and starts its life on the new platform.

**What it includes.** A window agreed with the business. A runbook with timed steps and owners. A freeze of writes to the old system. Final data synchronization and checks. Switching of names, routes and configuration. Verification with real transactions.

**Why it is needed.** Cutovers are where migrations fail visibly. A rehearsed runbook turns a risky night into a routine one.

<a id="sec_20_2_2"></a>

### 20.2.2 Rehearsals

**Definition.** Rehearsals run the cutover runbook in a test environment, or in production without the final switch, before the real window.

**Purpose.** They find missing steps and measure durations.

**What it includes.** Full rehearsals with production-sized data. Timings per step. Participants who will run the real cutover. Updates to the runbook after each rehearsal. At least one rehearsal that includes rollback.

**Why it is needed.** The first time a runbook runs, it takes longer than planned and misses steps. That first time should not be the real cutover.

<a id="sec_20_2_3"></a>

### 20.2.3 Rollback Plans

**Definition.** A rollback plan describes how to return to the old system if the cutover fails.

**Purpose.** It limits the damage of a failed cutover.

**What it includes.** Criteria that trigger rollback. Steps to switch names and traffic back. Handling of data written to the new system before rollback. A time after which rollback is no longer possible. Tests of rollback in rehearsal.

**Why it is needed.** Teams plan forward and hope. A tested rollback turns a failed cutover into a delay rather than an incident.

<a id="sec_20_2_4"></a>

### 20.2.4 Point of No Return

**Definition.** The point of no return is the step after which going back costs more than fixing forward.

**Purpose.** It makes the decision to continue or roll back explicit.

**What it includes.** A defined step, often when new data is written only to the new system. A decision meeting before it. Criteria for going past it. Plans to fix forward after it.

**Why it is needed.** Without a defined point, teams keep going because they have started. Naming the point forces a decision with the facts at hand.

<a id="sec_20_2_5"></a>

### 20.2.5 Communication During Cutover

**Definition.** Communication during cutover keeps stores, warehouses, partners and support informed of the switch and its status.

**Purpose.** It prevents confusion and duplicate incidents.

**What it includes.** Notices before the window. A single status channel during it. Contacts for each dependent team. A clear message at completion or rollback. Support staff briefed on symptoms.

**Why it is needed.** Stores that do not know about a cutover report its effects as incidents. A short notice saves hours of confusion.

**Example.** The retailer’s cutovers in waves 3 and 4 used one runbook template with timed steps and a point of no return. Every tier 1 component had a rollback rehearsal.

> [!WARNING]
>
> ### Common Pitfall
>
> The rollback nobody tested. A cutover fails at 02:00, and the team starts the rollback written in the plan. The old system’s replication was stopped, and the plan’s first step fails. Rehearse rollback, not only cutover.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide when a cutover is rolled back.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Predefined criteria, decided before the point of no return | Tier 1 components | Clear decisions; criteria to define |
> | Judgement of the cutover lead | Simple components | Flexible; pressure to continue |
> | No rollback, fix forward | Replaced systems where the old one is retired | Simple; higher stakes |

<a id="sec-migrating-data"></a>

## 20.3 Migrating Data without Downtime

Data is usually the longest part of a migration. This section describes how to move it with little or no downtime. <a href="#fig-20-3">Figure 20.3</a> shows the full copy, change capture and short switch of continuous replication.



<a id="fig-20-3"></a>

![Data migration by continuous replication: full copy, change capture, short switch](../../assets/diagrams/rendered/ch20-datamove.png)

*Figure 20.3: Data migration by continuous replication: full copy, change capture, short switch*



<a id="sec_20_3_1"></a>

### 20.3.1 Copy and Switch

**Definition.** Copy and switch migrates data by stopping the source, copying all data and starting the target.

**Purpose.** It is the simplest data migration.

**What it includes.** A downtime window as long as the copy and checks. Export and import tools. Checks of row counts and checksums. Simple rollback, because the source is unchanged.

**Why it is needed.** Copy and switch suits small databases and generous windows. For terabytes, the copy alone exceeds most windows.

<a id="sec_20_3_2"></a>

### 20.3.2 Continuous Replication

**Definition.** Continuous replication migrates data by an initial copy followed by <span data-term="change-data-capture">change data capture</span>, which keeps the target current until the switch.

**Purpose.** It reduces downtime to the time needed for the last changes and the switch.

**What it includes.** Database migration services or native replication. An initial load while the source stays in use. Capture of changes from logs. Monitoring of lag. A short freeze and switch when lag is near zero.

**Why it is needed.** Continuous replication turns a ten-hour copy into a fifteen-minute switch. It needs care with schema changes and unsupported data types.

<a id="sec_20_3_3"></a>

### 20.3.3 Verifying Data

**Definition.** Verifying data checks that the target holds the same data as the source and that applications work with it.

**Purpose.** It catches silent losses and conversions.

**What it includes.** Row counts per table. Checksums on samples or whole tables. Business checks, such as totals per day. Application tests against the target. Checks of character sets, time zones and precision.

**Why it is needed.** Engine changes alter data in subtle ways: time zones, rounding, sort orders. The retailer’s pricing migration found local times without zones in a rehearsal (<a href="ch07-storage-and-stateful-workloads.md#sec-storage-and-state">Chapter 7</a>).

<a id="sec_20_3_4"></a>

### 20.3.4 Reverse Replication

**Definition.** Reverse replication copies changes from the new system back to the old one after cutover.

**Purpose.** It keeps rollback possible after new data is written.

**What it includes.** Replication from target to source after the switch. Monitoring of reverse lag. A period after which reverse replication stops. Conflicts avoided by writing to one side only.

**Why it is needed.** Without reverse replication, rollback loses everything written since the switch. With it, rollback is possible for days.

<a id="sec_20_3_5"></a>

### 20.3.5 Large and Unstructured Data

**Definition.** Large and unstructured data covers object storage, files and archives that are too large for network transfer within the migration plan.

**Purpose.** It moves the bulk without blocking the migration.

**What it includes.** Transfer over interconnects, scheduled over weeks. Offline transfer devices for very large volumes. Incremental sync before cutover. Archives moved last or not at all.

**Why it is needed.** Network bandwidth sets the time for bulk transfer. At 1 Gbit/s, 100 TB takes more than nine days of full use.

<a id="tbl-20-1"></a>



Table 20.1: Market examples of server and database migration services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Server migration services | <span data-product="aws-application-migration-service">AWS Transform MGN</span>, <span data-product="azure-migrate">Azure Catalyst</span>, <span data-product="google-cloud-migration-center">Google Cloud Migration Center</span> | Source platforms supported, replication method and assessment features differ |
| Database migration services | <span data-product="aws-database-migration-service">AWS Database Migration Service</span>, <span data-product="azure-database-migration-service">Azure Database Migration Service</span>, <span data-product="google-cloud-database-migration-service">Google Cloud Database Migration Service</span> | Engines supported, change capture and heterogeneous conversion differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s pricing and promotions database moved to a managed open-source engine with change data capture and a night cutover (<a href="ch07-storage-and-stateful-workloads.md#sec-storage-and-state">Chapter 7</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> The schema change during replication. A team adds a column to the source while continuous replication runs. Replication stops silently, and the target falls six hours behind before the cutover. Freeze schema changes during replication.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a 1 TB tier 1 database is migrated.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Continuous replication with a short switch | Downtime must be minutes | Short outage; replication to monitor |
> | Copy and switch over a long window | A long weekend window is acceptable | Simple; long outage |
> | Dual writes from the application | Rare cases with no replication support | No downtime; complex and risky |

<a id="sec-migrating-networks"></a>

## 20.4 Migrating Networks and DNS

Systems find each other by names and addresses. This section describes how migrations handle them. <a href="#fig-20-4">Figure 20.4</a> shows lifetimes lowered, names switched and hidden callers found.



<a id="fig-20-4"></a>

![Names and addresses in a migration: lower lifetimes, switch names, find hidden callers](../../assets/diagrams/rendered/ch20-netmig.png)

*Figure 20.4: Names and addresses in a migration: lower lifetimes, switch names, find hidden callers*



<a id="sec_20_4_1"></a>

### 20.4.1 Names Rather Than Addresses

**Definition.** Names rather than addresses means systems refer to each other by DNS names that can be changed at cutover.

**Purpose.** It lets a migration switch callers by changing one record.

**What it includes.** DNS names for every service and database. Applications configured with names. Discovery of hard-coded addresses before cutover. Records owned by the migration team during the window.

**Why it is needed.** A caller with a hard-coded address keeps calling the old system after cutover. Each one is a failure waiting for the switch.

<a id="sec_20_4_2"></a>

### 20.4.2 DNS Lifetimes

**Definition.** DNS lifetimes, the time-to-live of records, control how quickly a change reaches clients.

**Purpose.** They set how fast a name switch takes effect.

**What it includes.** Lifetimes lowered days before cutover. Records switched at cutover. Lifetimes raised after stabilization. Checks that clients respect lifetimes.

**Why it is needed.** A record with a one-day lifetime keeps some clients on the old address for a day. Lower it well before the window.

<a id="sec_20_4_3"></a>

### 20.4.3 Hidden Callers

**Definition.** Hidden callers are systems that use a migrating component without appearing in its documented dependencies.

**Purpose.** Finding them prevents failures after cutover.

**What it includes.** Flow logs on the old system over weeks. Connection logs from databases. Firewall logs. Interviews with operations teams. A list of callers checked against the plan.

**Why it is needed.** Documentation lists the callers teams remember. Flow logs list the callers that exist, including monthly and yearly jobs.

<a id="sec_20_4_4"></a>

### 20.4.4 Address Overlaps and Connectivity

**Definition.** Address overlaps and connectivity cover the network paths between old and new locations during the migration.

**Purpose.** They keep both locations reachable while systems are split between them.

**What it includes.** Non-overlapping ranges between data centre and cloud (<a href="ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">Chapter 10</a>). Interconnect capacity for replication and split traffic. Firewall rules for both locations. Latency between components that are temporarily apart.

**Why it is needed.** During a migration, chatty components may sit in different places. Latency between them can break batch windows, as the retailer’s first wave showed (the *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy)).

<a id="sec_20_4_5"></a>

### 20.4.5 Retiring the Old Location

**Definition.** Retiring the old location removes the old system, its addresses and its rules after a migration.

**Purpose.** It closes paths and costs that migrations leave behind.

**What it includes.** Old systems set to read-only, then stopped, then removed. DNS records removed. Firewall rules and routes removed. Licences and contracts ended. Checks that nothing still calls the old addresses.

**Why it is needed.** Old systems left running keep receiving writes from forgotten callers. Read-only first makes them fail loudly instead of quietly.

**Example.** Before each wave 3 cutover, the retailer’s teams lowered DNS lifetimes to five minutes a week ahead. Flow logs from the data centre firewalls listed callers over 35 days.

> [!WARNING]
>
> ### Common Pitfall
>
> The old database still writable. After a cutover, the old database stays writable for safety. A forgotten job writes to it for a week, and the data is lost when it is switched off. Make the old system read-only at cutover.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what happens to the old system after cutover.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Read-only for a set period, then stopped | Most migrations | Forgotten callers fail visibly; rollback by reverse replication |
> | Kept writable with reverse replication | Rollback needed for days | Rollback possible; risk of writes on both sides |
> | Switched off at once | Simple components with no callers left | Clean; no rollback |

<a id="sec-migration-readiness"></a>

## 20.5 Migration Readiness

A migration should start only when it is ready. This section describes how readiness is checked. <a href="#fig-20-5">Figure 20.5</a> lists the readiness gates before a cutover window.



<a id="fig-20-5"></a>

![Readiness gates before a cutover window](../../assets/diagrams/rendered/ch20-ready.png)

*Figure 20.5: Readiness gates before a cutover window*



<a id="sec_20_5_1"></a>

### 20.5.1 Readiness Criteria

**Definition.** Readiness criteria are the conditions a component must meet before its cutover.

**Purpose.** They make the go or no-go decision objective.

**What it includes.** Dependencies listed and checked against flows. Performance tests passed. Rehearsals with timings. Rollback tested. Monitoring and alerts in place. Owners and support arranged. Business sign-off on the window.

**Why it is needed.** Without criteria, cutovers go ahead because the date was set. With them, a no-go is a normal result.

<a id="sec_20_5_2"></a>

### 20.5.2 Landing Zone Readiness

**Definition.** Landing zone readiness confirms that the accounts, networks, identity and guardrails the component needs are in place.

**Purpose.** It prevents cutovers blocked by missing platform pieces.

**What it includes.** Accounts provisioned. Network paths and DNS. Private endpoints. Identities and roles. Quotas checked. Guardrail exceptions approved where needed.

**Why it is needed.** A cutover that discovers a missing route or quota at 01:00 is a cutover that fails.

<a id="sec_20_5_3"></a>

### 20.5.3 Operational Readiness

**Definition.** Operational readiness confirms that the team can run the component on the new platform from the first hour.

**Purpose.** It avoids handing over a system nobody can operate.

**What it includes.** Monitoring and dashboards. Alerts routed to the right team. Runbooks for common failures. Backups configured and restored once. Support contracts. Training.

**Why it is needed.** The night after cutover is when unfamiliar problems appear. The team needs tools and runbooks ready.

<a id="sec_20_5_4"></a>

### 20.5.4 Go or No-Go Decisions

**Definition.** Go or no-go decisions are the formal points at which the migration lead decides to start or postpone a cutover.

**Purpose.** They make postponing an accepted choice.

**What it includes.** A decision meeting before the window. Criteria reviewed one by one. Business and operations represented. A recorded decision. A default of no-go when criteria fail.

**Why it is needed.** Postponing a cutover by a week costs little. A failed cutover in a peak period costs far more.

<a id="sec_20_5_5"></a>

### 20.5.5 Learning between Waves

**Definition.** Learning between waves feeds what each cutover taught into the next.

**Purpose.** It makes each wave smoother than the last.

**What it includes.** Reviews after each cutover. Updates to the runbook template and criteria. Shared lists of hidden callers and pitfalls. Metrics: duration, rollbacks, incidents after cutover.

**Why it is needed.** The retailer’s first-wave overrun led to encapsulated ERP interfaces in later waves. Each wave’s lessons belong in the next wave’s template.

**Example.** The retailer’s wave 3 and wave 4 cutovers used 14 readiness criteria. Two cutovers were postponed by a week, and none was rolled back after the point of no return.

> [!WARNING]
>
> ### Common Pitfall
>
> The date that could not move. A cutover goes ahead because the date was announced, with two criteria unmet. One of them, the rollback test, matters at 03:00. Treat no-go as a normal outcome.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who makes the go or no-go decision for a tier 1 cutover.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Migration lead with business and operations owners | Tier 1 components | Balanced decision; meeting needed |
> | Migration lead alone | Lower tiers | Fast; less business view |
> | Programme board | Very large cutovers | High-level backing; slow |

<a id="sec-replenishment-cutover"></a>

## 20.6 Worked Example — Cutting over Replenishment at Night

**Context and constraints.** In wave 3, the replenishment group’s planning database moved from the data centre to a managed engine in the cloud. It held about 1.1 TB. The calculation servers had been rehosted earlier. Replenishment had an impact tolerance of 24 hours (the *Enterprise Cloud Strategy Handbook*, <a href="ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a> (Infrastructure Resilience Strategy)). The nightly calculation started at 03:30 and fed orders to suppliers and warehouses by 06:00.

**Approach.** The architect planned a cutover between 23:00 and 03:00 on a Sunday night in month 15.

<a id="tbl-20-2"></a>



Table 20.2: The retailer’s night cutover of replenishment

| Step | Plan |
|:---|:---|
| Weeks before | Continuous replication with change data capture; schema freeze |
| Seven days before | DNS lifetime lowered to five minutes |
| Rehearsals | Two, one including rollback; switch measured at 40 minutes |
| Callers | 23 known callers from documents, checked against flow logs |
| Cutover | Freeze, final sync, checks, name switch, test calculation |
| Rollback | Reverse replication for seven days |



**Decisions.** The flow check found three callers missing from the documents. All 26 were updated to use the database name. <a href="#fig-20-6">Figure 20.6</a> follows the replenishment cutover and the old database left writable.



<a id="fig-20-6"></a>

![Replenishment cutover. Dashed arrows: the writable old database and the fix](../../assets/diagrams/rendered/ch20-replen.png)

*Figure 20.6: Replenishment cutover. Dashed arrows: the writable old database and the fix*



**Failure scenario.** At 01:20 the test calculation showed missing stock movements from two warehouses. Two warehouse jobs used a connection string with the old server’s address, set in a configuration file outside the documented callers. The flow check had seen them under a shared service account and grouped them with a known caller. The old database was still writable, so the jobs kept writing there. The team rolled back at 01:50, before the point of no return.

**Outcome.** The runbook gained a step that set the old database to read-only at the switch, so that missed callers would fail loudly. Flow checks split callers by host as well as account. The second attempt, a week later, finished in 2 hours 40 minutes. The calculation ran at 03:30 as usual.

> [!NOTE]
>
> ### Review Checklist — Migrating Workloads
>
> - □ Each component has a migration pattern and a follow-up plan where it was rehosted.
> - □ The cutover runbook has timed steps, owners, a point of no return and rollback criteria.
> - □ Rehearsals include a rollback.
> - □ Data moves by continuous replication with schema changes frozen.
> - □ Data is verified by counts, checksums and business checks.
> - □ DNS lifetimes are lowered in advance and callers use names, not addresses.
> - □ Callers are found from flow logs over at least a month, split by host and account.
> - □ The old system becomes read-only at cutover.

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- Choose migration patterns per component, and plan the follow-up for anything rehosted.
- Rehearse cutover and rollback, and name the point of no return in advance.
- Continuous replication shrinks data downtime to a short switch.
- Hidden callers are found from flows, and read-only old systems make missed ones fail loudly.
- Readiness criteria make a no-go decision normal rather than a failure.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  Which of your rehosted applications still wait for their promised follow-up?
2.  When did you last rehearse a rollback?
3.  How do your systems refer to their databases: by name or by address?
4.  How far back do your flow logs go for systems about to migrate?
5.  What would make you postpone your next cutover?

<a id="sec_20_8"></a>

## 20.8 Further Reading

- *Enterprise Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-cloud-platform-strategy) (Cloud and Platform Strategy): migration waves at enterprise level.
- *Data Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems) (Distributed Data Systems): replication and data movement.
- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): migration in solution designs.

---

← [19. Identity, Access and Security by Design](ch19-identity-access-and-security.md) · [Contents](../../README.md) · [21. Multi-Cloud and Portable Solutions](ch21-multi-cloud-and-portable.md) →
