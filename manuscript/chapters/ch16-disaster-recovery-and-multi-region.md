← [15. Availability and Multi-Zone Design](ch15-availability-and-multi-zone.md) · [Contents](../../README.md) · [17. Performance, Capacity and Observability](ch17-performance-capacity-and-observability.md) →

<a id="sec-disaster-recovery"></a>

# 16. Disaster Recovery and Multi-Region Architecture

Zones protect against the loss of a data centre. Regions protect against the loss of an area, a provider’s regional control plane or a large incident. Attacks need something more: copies that attackers cannot reach and a way to rebuild from them. This chapter describes recovery objectives in design and the topologies that meet them. It covers immutable backups and rebuilding after ransomware, data replication across regions and testing recovery. It closes with rebuilding the retailer’s accounts and clusters after a simulated attack.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A tier 1 solution must recover in another region within hours.
> - A failover test takes far longer than the objective.
> - The board asks whether the enterprise could recover from ransomware that reaches the cloud accounts.
> - Replication between regions is in place, and nobody knows how much data a failover would lose.
> - Recovery plans exist on paper but have never been run end to end.

> [!TIP]
>
> ### Key Takeaway
>
> Recovery objectives per service drive the choice of topology, from backups to active-active. Data replication, compute capacity, identity, DNS and traffic all move together, by tested runbooks. Immutable copies in a separate domain and the ability to rebuild from code protect against attacks that reach production. Only tests show the real recovery time, so tests run regularly, from failover to full rebuild.

<a id="sec-recovery-objectives"></a>

## 16.1 Recovery Objectives in Design

Recovery objectives set how fast a service must return and how much data it may lose. This section describes how they shape designs. <a href="#fig-16-1">Figure 16.1</a> leads from business tolerance to design and test.



<a id="fig-16-1"></a>

![Recovery objectives: from business tolerance to design and test](../../assets/diagrams/rendered/ch16-objectives.png)

*Figure 16.1: Recovery objectives: from business tolerance to design and test*



<a id="sec_16_1_1"></a>

### 16.1.1 Recovery Time and Recovery Point

**Definition.** The <span data-term="recovery-time-objective">recovery time objective</span> is the maximum time to restore a service after a disaster. The <span data-term="recovery-point-objective">recovery point objective</span> is the maximum data loss, expressed as a time.

**Purpose.** They turn business tolerance into design targets.

**What it includes.** Objectives per solution and per data store. Derivation from the business service’s <span data-term="impact-tolerance">impact tolerance</span> (the *Enterprise Cloud Strategy Handbook*, <a href="ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a> (Infrastructure Resilience Strategy)). Separate objectives for regional failure and for destructive attack. Agreement with service owners.

**Why it is needed.** Without objectives, teams either over-build or under-build. With them, each design choice can be checked against a number.

<a id="sec_16_1_2"></a>

### 16.1.2 Objectives per Scenario

**Definition.** Objectives per scenario set different recovery targets for different kinds of disaster.

**Purpose.** They reflect that recovering from a region outage and recovering from ransomware are different problems.

**What it includes.** Zone failure: no data loss and minutes of interruption for tier 1. Region failure: recovery in hours, data loss in minutes. Destructive attack: recovery in about a day from immutable copies, data loss up to the last clean copy. Provider exit: weeks (the *Enterprise Cloud Strategy Handbook*, <a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a> (Concentration, Exit and Provider Risk)).

**Why it is needed.** A one-hour objective for ransomware is not realistic for most enterprises. Separate objectives keep plans honest and show where manual or offline bridges are needed.

<a id="sec_16_1_3"></a>

### 16.1.3 What Must Recover Together

**Definition.** What must recover together is the set of components and dependencies that a solution needs in the recovery region to work.

**Purpose.** It prevents recovering the application without what it depends on.

**What it includes.** Compute and data. Identity for users and workloads. DNS and certificates. Network paths to stores, partners and providers. Secrets and keys. Shared platform services. Third-party allow lists that include the recovery region’s addresses.

**Why it is needed.** The retailer’s first regional test failed partly on an expired certificate. Design review had already found identity in one region (<a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>). Recovery is a property of the whole path, not of the database.

<a id="sec_16_1_4"></a>

### 16.1.4 Recovery Tiers and Costs

**Definition.** Recovery tiers and costs link the objectives of each solution to the cost of meeting them.

**Purpose.** They show the business what faster recovery costs.

**What it includes.** Cost per topology: backup and restore, pilot light, warm standby, active-active. Costs of replication, idle capacity, licences and tests. Costs reported per tier. Trade-offs presented to service owners.

**Why it is needed.** Each step towards zero downtime costs more. Showing the cost lets owners choose objectives they will pay for.

<a id="sec_16_1_5"></a>

### 16.1.5 Recording Objectives in the Design

**Definition.** Recording objectives in the design places each solution’s objectives, topology and test results in its architecture documents.

**Purpose.** It makes recovery a reviewable part of the design.

**What it includes.** Objectives per scenario. Topology and replication per data store. Recovery runbook links. Last test date and measured times. Known gaps and their plans (<a href="ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a>).

**Why it is needed.** Objectives in a separate continuity plan drift from the design. In the design, they change when the design changes.

**Example.** For a zone failure, the order platform’s target was no data loss and minutes of interruption. For database corruption or a failed database failover, the recovery point objective was 5 minutes and the recovery time objective 1 hour (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>). For a regional failure, the targets were 5 minutes and 4 hours; for a destructive attack, 24 hours.

> [!WARNING]
>
> ### Common Pitfall
>
> One objective for every disaster. A solution states a one-hour recovery time for all scenarios. The ransomware plan assumes the same, and nobody tests it. Set objectives per scenario and test each.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the recovery objective for a tier 1 solution in a regional failure.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hours, with warm standby | Most tier 1 solutions | Moderate cost; failover steps |
> | Minutes, with active-active | Revenue loss per minute is high and data allows it | Fast recovery; complex data design |
> | A day, from backups | Tier 1 with tolerant users | Cheap; long outage |

*Developed as a case:* [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html).

<a id="sec-recovery-topologies"></a>

## 16.2 Recovery Topologies

Recovery topologies describe how much of a solution runs in the recovery region before a disaster. This section compares them. <a href="#fig-16-2">Figure 16.2</a> orders the recovery topologies from cheapest to fastest.



<a id="fig-16-2"></a>

![Recovery topologies from cheapest to fastest](../../assets/diagrams/rendered/ch16-topologies.png)

*Figure 16.2: Recovery topologies from cheapest to fastest*



<a id="sec_16_2_1"></a>

### 16.2.1 Backup and Restore

**Definition.** Backup and restore recovers a solution by recreating its infrastructure and restoring data from backups in another region.

**Purpose.** It gives the cheapest regional recovery.

**What it includes.** Backups copied to another region. Infrastructure code to recreate the environment. Restore procedures tested. Recovery time in hours to a day, depending on data size.

**Why it is needed.** Backup and restore suits tier 2 and tier 3 solutions. For large data stores, restore time alone can exceed tier 1 objectives.

<a id="sec_16_2_2"></a>

### 16.2.2 Pilot Light

**Definition.** Pilot light keeps data replicated to the recovery region with minimal compute, which is started when needed.

**Purpose.** It shortens recovery by avoiding data restore.

**What it includes.** Continuous replication of databases and storage. Core infrastructure, such as networks and identity, in place. Compute created or scaled from zero at failover. Quotas checked in advance.

**Why it is needed.** Pilot light depends on creating compute during the disaster. If capacity or the control plane is constrained, recovery slows.

<a id="sec_16_2_3"></a>

### 16.2.3 Warm Standby

**Definition.** <span data-term="warm-standby">Warm standby</span> runs a smaller, working copy of the solution in the recovery region, scaled up at failover.

**Purpose.** It gives recovery in one to a few hours without the cost of a full copy.

**What it includes.** Replicated data. A running, smaller cluster or instance set. Regular tests against the standby. Scale-up steps in the runbook. Traffic shift by the global entry (<a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>).

**Why it is needed.** Warm standby is the usual choice for tier 1. It proves daily that the recovery region works, at a fraction of active-active cost.

<a id="sec_16_2_4"></a>

### 16.2.4 Active-Active Across Regions

**Definition.** Active-active across regions serves users from both regions at all times.

**Purpose.** It gives the fastest recovery and spreads load.

**What it includes.** Data designs that accept writes in both regions or partition users by region. Conflict handling. Global entry with health-based routing. Full capacity for the loss of one region.

**Why it is needed.** Active-active is expensive and complex for writing workloads. It suits read-heavy services, partitioned services and services where minutes of downtime cost too much.

<a id="sec_16_2_5"></a>

### 16.2.5 Choosing per Component

**Definition.** Choosing per component assigns a topology to each part of a solution rather than one to the whole.

**Purpose.** It matches cost to need inside a solution.

**What it includes.** Active-active for static content and catalogue reads. Warm standby for checkout and its database. Pilot light for reporting. Backup and restore for batch tools. A recovery order that brings components up in dependency order.

**Why it is needed.** A whole solution in one topology either costs too much or recovers too slowly. Per-component choices give most of the speed for much less.

<a id="tbl-16-1"></a>



Table 16.1: Market examples of recovery and Kubernetes backup services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Cloud recovery services | <span data-product="aws-elastic-disaster-recovery">AWS Elastic Disaster Recovery</span>, <span data-product="azure-site-recovery">Azure Site Recovery</span>, Google Cloud <span data-product="google-backup-and-dr">Backup and DR Service</span> | Supported workloads, replication method and recovery orchestration differ |
| Kubernetes backup and recovery | <span data-product="velero">Velero</span>, <span data-product="veeam-kasten">Veeam Kasten</span> | Application awareness, storage support and immutability features differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The order platform used warm standby for checkout and its database, with a standby cluster a third of the primary’s size from month 19. Static content and catalogue reads ran active-active through the CDN and the global balancer.

> [!WARNING]
>
> ### Common Pitfall
>
> Pilot light without quotas. A pilot light design needs 120 nodes in the recovery region at failover. The region’s quota allows 40, and raising it takes a day. Check quotas and capacity for the recovery region in advance.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the topology for a tier 1 checkout service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Warm standby | Recovery within hours, cost matters | Proven standby; scale-up step |
> | Active-active | Downtime cost very high, data partitionable | Fastest; complex and costly |
> | Pilot light | Budget tight, recovery in a few hours acceptable | Cheaper; depends on creating compute |

*Developed as a case:* [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html).

<a id="sec-immutable-backups"></a>

## 16.3 Immutable Backups and Rebuilding after Ransomware

Attacks that reach production accounts can also reach their backups and replicas. This section describes how to recover from them. <a href="#fig-16-3">Figure 16.3</a> shows immutable copies in a separate domain and a rebuild from code in a clean environment.



<a id="fig-16-3"></a>

![Recovery from attack: immutable copies in a separate domain, rebuild from code in a clean environment](../../assets/diagrams/rendered/ch16-vault.png)

*Figure 16.3: Recovery from attack: immutable copies in a separate domain, rebuild from code in a clean environment*



<a id="sec_16_3_1"></a>

### 16.3.1 Why Replication Is Not Enough

**Definition.** Why replication is not enough explains that replicas copy destruction as faithfully as data.

**Purpose.** It separates protection against failures from protection against attacks.

**What it includes.** Replicas that receive encrypted or deleted data within seconds. Snapshots deletable by administrators. Backups in the same account as production. Attackers who target backups first.

**Why it is needed.** Ransomware groups look for backups before they encrypt. If production credentials can delete backups, so can the attacker.

<a id="sec_16_3_2"></a>

### 16.3.2 Immutable Copies

**Definition.** An <span data-term="immutable-copy">immutable copy</span> is a backup that cannot be changed or deleted for a set period, even by administrators.

**Purpose.** It guarantees a clean copy to recover from.

**What it includes.** Object lock or vault features in compliance mode. Retention long enough to cover undetected attacks. Copies in a separate account and organization. Separate credentials and break-glass access. Regular checks that copies are complete and restorable.

**Why it is needed.** Immutability protects against deletion. Separation protects against attackers who hold production administrator rights.

<a id="sec_16_3_3"></a>

### 16.3.3 Isolated Recovery Environments

**Definition.** An <span data-term="isolated-recovery-environment">isolated recovery environment</span> is a clean set of accounts and networks where systems are restored and checked before returning to service.

**Purpose.** It prevents restoring systems into an environment the attacker still controls.

**What it includes.** Accounts in a separate organization. Networks with no paths to production. Identity separate from production. Tools to scan restored data and images. A process to promote clean systems.

**Why it is needed.** Restoring into compromised accounts lets the attacker in again. A clean room costs little when idle and decides the outcome when needed.

<a id="sec_16_3_4"></a>

### 16.3.4 Rebuilding from Code

**Definition.** Rebuilding from code recreates accounts, networks, clusters and services from version-controlled definitions and trusted artefacts.

**Purpose.** It replaces infected infrastructure rather than cleaning it.

**What it includes.** Infrastructure code for landing zones, networks and clusters (the *Infrastructure Engineering Handbook*). Copies of code repositories in the vault. Signed container images and base images in a vault registry. Pipelines that can run from the clean environment. Secrets and keys recoverable outside production.

**Why it is needed.** Cleaning a compromised environment is slow and uncertain. Rebuilding from trusted code and artefacts is faster and more certain, if everything needed is in the vault.

<a id="sec_16_3_5"></a>

### 16.3.5 Bridges During Long Recovery

**Definition.** Bridges during long recovery are manual, offline or reduced ways of working while systems are rebuilt.

**Purpose.** They cover the gap between short business tolerances and day-long recovery.

**What it includes.** Stores selling offline. Warehouses picking from cached orders. Manual order taking. Priority lists for which services return first. Decisions approved by the board.

**Why it is needed.** Recovery from attack takes about a day even with good preparation. Bridges decide whether the business survives that day. The *Security Architecture Handbook*, [Chapter 21](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture) (Cyber Resilience Architecture), describes vaults and clean rooms.

**Example.** The retailer’s recovery vault ran in a separate cloud organization with immutable copies kept for 35 days. Production credentials had no rights in the vault.

> [!WARNING]
>
> ### Common Pitfall
>
> The backup admin. An attacker compromises a cloud administrator account and deletes every snapshot before starting encryption. The backups were in the same account. Keep immutable copies in a separate organization.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where immutable copies of a tier 1 solution are kept.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate organization with compliance-mode locks | Tier 0 and tier 1 data | Strong isolation; separate operations |
> | Separate account in the same organization | Tier 2 data | Simpler; organization admins can reach it |
> | Same account with locks | Low-tier data | Cheapest; weaker against admin compromise |

*Developed as a case:* [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html).

<a id="sec-data-replication"></a>

## 16.4 Data Replication across Regions

Data is the hardest part of multi-region design. This section describes replication options and their consequences. <a href="#fig-16-4">Figure 16.4</a> shows synchronous replication within the region and asynchronous between regions.



<a id="fig-16-4"></a>

![Replication across regions: synchronous within the region, asynchronous between regions](../../assets/diagrams/rendered/ch16-replication.png)

*Figure 16.4: Replication across regions: synchronous within the region, asynchronous between regions*



<a id="sec_16_4_1"></a>

### 16.4.1 Synchronous and Asynchronous Replication

**Definition.** Synchronous replication confirms writes only after the copy has them; asynchronous replication confirms first and copies afterwards.

**Purpose.** It sets the trade-off between data loss and latency.

**What it includes.** Synchronous within a region, across zones, with small latency cost. Asynchronous between regions, with lag. Data loss on failover equal to the lag. Monitoring of lag.

**Why it is needed.** Synchronous replication across regions adds the round trip to every write. Most solutions accept seconds of data loss between regions instead.

<a id="sec_16_4_2"></a>

### 16.4.2 Replication Lag

**Definition.** <span data-term="replication-lag">Replication lag</span> is the delay between a write in the primary and its appearance in a replica.

**Purpose.** It is the real recovery point for asynchronous replication.

**What it includes.** Lag measured continuously. Alerts when lag exceeds the recovery point objective. Causes: write bursts, network paths, large transactions. Lag during peaks, which is usually the highest.

**Why it is needed.** A five-minute recovery point needs lag below five minutes at the busiest hour. Measure lag at peaks, not averages.

<a id="sec_16_4_3"></a>

### 16.4.3 Replicating Storage and Queues

**Definition.** Replicating storage and queues covers object storage, file shares, queues and caches across regions.

**Purpose.** It ensures every data store, not only the database, is in the recovery region.

**What it includes.** Object storage replication rules. File share replication or backup. Queue messages: replicated, rebuilt from sources or accepted as lost. Caches rebuilt rather than replicated. Search indexes rebuilt from data.

**Why it is needed.** Teams replicate the database and forget the images, the queues and the search index. Each data store needs a decision.

<a id="sec_16_4_4"></a>

### 16.4.4 Consistency after Failover

**Definition.** Consistency after failover describes the state of data in the recovery region and how to reconcile it.

**Purpose.** It prevents lost or duplicated orders and payments.

**What it includes.** Transactions lost in the lag. Reconciliation with payment providers and partners. Idempotent processing of replayed events. Checks before reopening to customers. Procedures for failback.

**Why it is needed.** After a failover with 20 seconds of lag, some orders exist at the payment provider but not in the database. Reconciliation finds and fixes them.

<a id="sec_16_4_5"></a>

### 16.4.5 Data Residency in Replication

**Definition.** Data residency in replication ensures that copies stay in permitted locations.

**Purpose.** It keeps recovery designs within legal limits.

**What it includes.** Recovery regions within the permitted area, such as the EU. Replication rules that exclude other regions. Backups and vaults in permitted locations. Records of where each copy is (the *Enterprise Cloud Strategy Handbook*, <a href="ch17-performance-capacity-and-observability.md#sec-performance-capacity">Chapter 17</a> (Sovereignty, Regulation and Data Residency)).

**Why it is needed.** A recovery region outside the permitted area turns a resilience measure into a compliance breach.

**Example.** The order database replicated asynchronously to the second EU region with lag below 20 seconds (<a href="ch07-storage-and-stateful-workloads.md#sec-storage-and-state">Chapter 7</a>). Images replicated by storage rules; the search index was rebuilt from the catalogue in the recovery region.

> [!WARNING]
>
> ### Common Pitfall
>
> The forgotten queue. After a regional failover, orders are in the recovery region’s database, but 4,000 confirmation messages were in a queue that was not replicated. Customers receive no confirmations. Decide for every data store.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a tier 1 database replicates to its recovery region.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Asynchronous with lag monitoring | Most tier 1 databases | Low latency; seconds of loss |
> | Synchronous across regions | Zero data loss required and latency acceptable | No loss; slower writes |
> | Backups only | Tier 2 data | Cheap; hours of loss |

<a id="sec-testing-recovery"></a>

## 16.5 Testing Recovery

Recovery plans are hypotheses until tested. This section describes how to test them. <a href="#fig-16-5">Figure 16.5</a> orders the recovery tests from restore checks to full rebuild.



<a id="fig-16-5"></a>

![Recovery tests from restore checks to full rebuild](../../assets/diagrams/rendered/ch16-tests.png)

*Figure 16.5: Recovery tests from restore checks to full rebuild*



<a id="sec_16_5_1"></a>

### 16.5.1 Restore Tests

**Definition.** Restore tests check that backups can be restored and that the restored data is complete and usable.

**Purpose.** They prove that backups work.

**What it includes.** Automated restores of databases and volumes. Checks of data integrity and application start-up. Measured restore times. Monthly cadence for tier 1 data. Records of results.

**Why it is needed.** Backups that have never been restored are hopes. Monthly restores catch broken backups before they are needed.

<a id="sec_16_5_2"></a>

### 16.5.2 Regional Failover Tests

**Definition.** Regional failover tests move a solution to its recovery region and back.

**Purpose.** They measure real recovery time and expose missing steps.

**What it includes.** Planned tests with business agreement. Full path: data promotion, compute scale-up, identity, DNS, traffic, partners. Failback. Measured times per step. Findings fixed and retested.

**Why it is needed.** The first test usually takes much longer than the objective. Each test shortens the next.

<a id="sec_16_5_3"></a>

### 16.5.3 Rebuild Exercises

**Definition.** Rebuild exercises recreate a solution from the vault in an isolated recovery environment.

**Purpose.** They test recovery from attack, which failover cannot.

**What it includes.** Assumption that production accounts are compromised. Rebuild of accounts, networks and clusters from code in the vault. Restore of data from immutable copies. Images and secrets from vault copies. Measured time to a working service.

**Why it is needed.** Rebuild exercises find dependencies on production that nobody noticed: a registry, a pipeline, a secret. Finding them in an exercise is cheap.

<a id="sec_16_5_4"></a>

### 16.5.4 Game Days and People

**Definition.** Game days and people describe the human side of recovery tests: who decides, who acts and how they communicate.

**Purpose.** They prepare people for the decisions recovery needs.

**What it includes.** Decision makers present. Communication with stores, customers and partners. Rotating participants so knowledge spreads. Reviews after each test. Runbooks updated (<a href="ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a>).

**Why it is needed.** The year 3 regional outage showed that the decision to fail over took 27 minutes. People need practice deciding, not only executing.

<a id="sec_16_5_5"></a>

### 16.5.5 Feeding Results Back into Design

**Definition.** Feeding results back into design updates objectives, topologies and runbooks from what tests measure.

**Purpose.** It turns tests into improvements.

**What it includes.** Measured times compared with objectives. Findings tracked to closure. Design changes, such as more automation or different topologies. Reports to service owners. Plans recorded in decision records.

**Why it is needed.** A test that ends with a report and no change is a waste. Results should change the next design.

**Example.** The order platform’s first failover in month 14 took 5 hours 40 minutes. After the fixes in this chapter and <a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>, the test in month 20 took 1 hour 50 minutes from the decision.

> [!WARNING]
>
> ### Common Pitfall
>
> The test that skipped the hard part. A team tests failover by promoting the database replica and calls it done. Identity, DNS, partner allow lists and traffic stay in the primary region. Test the whole path.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how often a tier 1 solution tests regional failover.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Twice a year, including failback | Most tier 1 solutions | Current evidence; planning effort |
> | Yearly | Stable solutions with automation | Less effort; findings age |
> | Only on major changes | Tier 2 solutions | Least effort; drift between tests |

<a id="sec-rebuilding-after-attack"></a>

## 16.6 Worked Example — Rebuilding Accounts and Clusters after an Attack

**Context and constraints.** In year 3 the security team ran a rebuild exercise for the order platform. The scenario assumed that an attacker held administrator rights in the production organization. Replicas and production backups could not be trusted. The objective was a working order platform within 24 hours, built only from the vault (the *Security Architecture Handbook*, [Chapter 21](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture) (Cyber Resilience Architecture)).

**Approach.** The architect listed what the rebuild needed and where each item came from.

<a id="tbl-16-2"></a>



Table 16.2: What the retailer’s rebuild needed and where it came from

| Need | Source in the exercise |
|:---|:---|
| Landing zone, networks, clusters | Infrastructure code copied to the vault |
| Container images | Vault registry with signed copies |
| Application data | Immutable database copies and image storage copies |
| Secrets and keys | Vault key store with separate administrators |
| Identity | Recovery identity tenant with break-glass accounts |
| Pipelines | Pipeline definitions from the vault, runners in the clean accounts |



**Decisions.** Nothing could be pulled from production during the rebuild. Bridges kept stores and warehouses running. <a href="#fig-16-6">Figure 16.6</a> follows the rebuild from the vault and the registry dependency found in the first exercise.



<a id="fig-16-6"></a>

![Rebuild from the vault. Dashed arrows: the registry dependency found in the first exercise and its fix](../../assets/diagrams/rendered/ch16-rebuild.png)

*Figure 16.6: Rebuild from the vault. Dashed arrows: the registry dependency found in the first exercise and its fix*



**Failure scenario.** The first exercise, in month 27, took 34 hours. The infrastructure code was in the vault, but the cluster manifests pointed to the production container registry. The team rebuilt 41 images from source in the clean environment, which took nine hours. Two base images needed a build tool that was itself only in production.

**Outcome.** Signed copies of every released image and base image went to the vault registry weekly. The vault copies of the manifests gained the vault registry setting. The second exercise, in month 33, built a working order platform in 22 hours. Store and warehouse bridges covered the gap between the rebuild time and two tolerances: the stores’ two hours offline and online ordering’s four hours.

> [!NOTE]
>
> ### Review Checklist — Disaster Recovery and Multi-Region Architecture
>
> - □ Each solution has recovery objectives per scenario, derived from business tolerance.
> - □ Topologies are chosen per component and checked against objectives.
> - □ Identity, DNS, certificates and partner paths are part of the recovery design.
> - □ Immutable copies live in a separate organization that production credentials cannot reach.
> - □ Code, images, secrets and pipelines needed for a rebuild are in the vault.
> - □ Every data store, including queues and indexes, has a replication or rebuild decision.
> - □ Replication lag is measured at peak and alerted against the recovery point.
> - □ Restores run monthly, failovers twice a year and rebuilds yearly, with results fed back.

*Developed as a case:* [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html).

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- Recovery objectives differ by scenario: zone, region, attack and exit each need their own.
- Warm standby is the usual tier 1 topology; choose per component for the best cost.
- Replication copies destruction; immutable copies in a separate domain and rebuild from code recover from attacks.
- Every data store needs a decision, and lag at peak is the real recovery point.
- Only tests show real recovery times; each test should change the design.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  What are your recovery objectives for a regional failure and for a destructive attack?
2.  Could an attacker with production administrator rights delete your backups?
3.  What would a rebuild of your most important solution need from production today?
4.  Which data stores in your solutions have no replication or rebuild decision?
5.  How long did your last regional failover test take, and what changed after it?

<a id="sec_16_8"></a>

## 16.8 Further Reading

- *Data Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery) (Backup, Restore and Disaster Recovery): data recovery in depth.
- *Security Architecture Handbook*, [Chapter 21](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture) (Cyber Resilience Architecture): vaults, clean rooms and recovery from attack.
- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): recovery in solution designs.
- <span data-source="iso-22301">ISO 22301</span>: business continuity management systems.
- <span data-source="nist-sp-800-34r1">NIST SP 800-34 Rev. 1</span>: contingency planning for information systems.

---

← [15. Availability and Multi-Zone Design](ch15-availability-and-multi-zone.md) · [Contents](../../README.md) · [17. Performance, Capacity and Observability](ch17-performance-capacity-and-observability.md) →
