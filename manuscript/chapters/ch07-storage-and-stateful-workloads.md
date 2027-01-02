← [6. Kubernetes Platform Architecture](ch06-kubernetes-platform-architecture.md) · [Contents](../../README.md) · [8. Infrastructure for AI: Accelerators and Agent Sandboxes](ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md) →

<a id="sec-storage-and-state"></a>

# 7. Storage and Stateful Workloads

Stateless services can be replaced, moved and scaled at will. State cannot: it must be stored, replicated, backed up and kept consistent through failures. This chapter covers the infrastructure side of state: volumes and persistent storage, the choice between managed and self-run databases, and file and object storage in solutions. It explains how to place data near compute and how to keep state correct during failover. It closes with the retailer moving its pricing database to a managed service. The *Data Architecture Handbook* covers data models and stores in depth; this chapter covers where and how they run.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A design must decide where each component keeps its state and how it survives failures.
> - Teams want to run databases on Kubernetes and the platform team is unsure.
> - A migrated database costs more in licences and operations than expected.
> - Latency between services and their data is higher than the budget allows.
> - A failover test loses data or leaves two copies that both accept writes.

> [!TIP]
>
> ### Key Takeaway
>
> State decides how a solution fails and recovers. Choose storage by access pattern and durability, prefer managed databases unless control needs are real, and place data near the compute that uses it most. Design failover so that exactly one copy accepts writes, and test that data survives with the loss the recovery point allows.

<a id="sec-volumes-and-persistent-storage"></a>

## 7.1 Volumes and Persistent Storage

Block volumes give compute instances and containers durable disks. This section describes their kinds and how they behave in failures. <a href="#fig-7-1">Figure 7.1</a> shows zonal and regional volumes, local disks and snapshots.



<a id="fig-7-1"></a>

![Persistent storage for compute: zonal and regional volumes, local disks and snapshots](../../assets/diagrams/rendered/ch07-volumes.png)

*Figure 7.1: Persistent storage for compute: zonal and regional volumes, local disks and snapshots*



<a id="sec_7_1_1"></a>

### 7.1.1 Block Volumes

**Definition.** A block volume is a network-attached disk that a virtual machine or container mounts as a device.

**Purpose.** It gives compute durable storage that survives restarts and replacements.

**What it includes.** Performance tiers by throughput and operations per second. Sizes and growth. Encryption at rest. Attachment to one instance at a time, in most cases. Zonal scope: the volume lives in one zone.

**Why it is needed.** Zonal volumes tie their workload to a zone. When the zone fails, the volume is unavailable until the zone returns or the data is restored elsewhere.

<a id="sec_7_1_2"></a>

### 7.1.2 Regional and Replicated Volumes

**Definition.** Regional and replicated volumes copy data synchronously across two or more zones.

**Purpose.** They let a stateful workload restart in another zone without data loss.

**What it includes.** Synchronous replication between zones. Higher latency and cost than zonal volumes. Failover by attaching the volume in the surviving zone. Support in some providers and storage products only.

**Why it is needed.** Replicated volumes simplify zone recovery for self-run stateful software. Managed databases usually replicate at the database level instead, which is more efficient.

<a id="sec_7_1_3"></a>

### 7.1.3 Local Disks

**Definition.** Local disks are storage physically attached to the host that runs an instance.

**Purpose.** They give the highest performance for temporary or replicated data.

**What it includes.** Very low latency and high throughput. Data lost when the instance stops or moves. Use for caches, scratch space and software that replicates its own data across nodes.

**Why it is needed.** Local disks suit distributed databases and caches that keep several copies. They are dangerous for any data kept only once.

<a id="sec_7_1_4"></a>

### 7.1.4 Persistent Storage on Kubernetes

**Definition.** Persistent storage on Kubernetes is the way clusters provide durable volumes to pods through storage classes and claims.

**Purpose.** It lets stateful workloads run on a cluster with storage managed by the platform.

**What it includes.** Storage classes that map to provider volumes or storage products. Claims that request volumes for pods. Drivers that follow the Container Storage Interface. Topology rules that keep pods in the zone of their volume. Snapshots and backup tools for volumes (the *Infrastructure Engineering Handbook*).

**Why it is needed.** Kubernetes storage works well for many stateful components. The platform must state which storage classes exist, what they survive and how they are backed up.

<a id="sec_7_1_5"></a>

### 7.1.5 Snapshots and Volume Backups

**Definition.** Snapshots and volume backups are point-in-time copies of volumes kept separately from the original.

**Purpose.** They allow recovery from deletion, corruption and ransomware.

**What it includes.** Snapshot schedules and retention. Copies to another account and region. Immutable retention for critical data. Consistency: crash-consistent or application-consistent copies. Restore tests. <a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a> covers recovery.

**Why it is needed.** A snapshot in the same account as the volume can be deleted by the same attacker. Copy critical snapshots to a separate account with immutable retention.

<a id="tbl-7-1"></a>



Table 7.1: Market examples of storage for Kubernetes (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Storage for Kubernetes clusters | <span data-product="longhorn">Longhorn</span>, <span data-product="openebs">OpenEBS</span>, <span data-product="portworx">Portworx</span>, <span data-product="rook">Rook</span> with Ceph | Replication model, performance, operating effort and support differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s shared clusters offered three storage classes: zonal standard, zonal fast and regional replicated. Snapshots of every persistent volume went daily to the backup account, with 35 days of immutable retention. Until month 25, copies to the second region left out the zonal fast class.

> [!WARNING]
>
> ### Common Pitfall
>
> The single-zone database. A team runs a self-managed database on a zonal volume in a three-zone cluster. When the zone fails, the pods cannot start elsewhere because the volume is stuck. Use replicated storage or database-level replication.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a self-run stateful component keeps its data on Kubernetes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider zonal volumes with application replication | Software replicates its own data | Efficient; relies on the software’s replication |
> | Regional replicated volumes | Software has no replication of its own | Zone recovery without data loss; higher cost and latency |
> | Storage product on the cluster | Many stateful components with shared needs | Features and portability; another system to run |

<a id="sec-managed-or-self-run-databases"></a>

## 7.2 Managed or Self-Run Databases

Databases are the most demanding stateful components. This section describes when to use managed services and when to run them oneself. <a href="#fig-7-2">Figure 7.2</a> compares a managed database, an operator on Kubernetes and a self-run database.



<a id="fig-7-2"></a>

![Running databases: managed service, operator on Kubernetes or self-run on machines](../../assets/diagrams/rendered/ch07-databases.png)

*Figure 7.2: Running databases: managed service, operator on Kubernetes or self-run on machines*



<a id="sec_7_2_1"></a>

### 7.2.1 Managed Database Services

**Definition.** Managed database services are provider offerings that run a database engine, including patching, backups, replication and failover.

**Purpose.** They remove most of the operational work of databases.

**What it includes.** Relational, key-value, document, search and other engines. Automated backups and point-in-time restore. Standby replicas in another zone. Read replicas and cross-region replicas. Limits on versions, extensions and settings. The *Data Architecture Handbook*, [Chapter 3](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores) (Choosing Data Stores), covers engine choice.

**Why it is needed.** Managed databases are the default for new solutions. Their limits on extensions and tuning are the main reasons to look elsewhere.

<a id="sec_7_2_2"></a>

### 7.2.2 Databases on Kubernetes with Operators

**Definition.** Databases on Kubernetes with operators run database engines as cluster workloads, with an operator that automates deployment, failover and backups.

**Purpose.** They give portable, automated databases on the enterprise’s own platform.

**What it includes.** Operators for common engines. Replication and failover managed by the operator. Backups to object storage. Storage classes with suitable performance. Skills in both the engine and Kubernetes.

**Why it is needed.** Operators have matured, and many teams run databases on Kubernetes well. They still leave the team responsible for failures that a managed service would handle.

<a id="sec_7_2_3"></a>

### 7.2.3 Self-Run Databases on Virtual Machines

**Definition.** Self-run databases on virtual machines install and operate an engine on machines the customer manages.

**Purpose.** They serve engines and settings that neither managed services nor operators support.

**What it includes.** Full control of versions, settings and extensions. Licences tied to cores or hosts. Customer-run patching, backups and failover. Dedicated hosts for licence compliance.

**Why it is needed.** Self-run databases need skilled staff around the clock. Keep them for engines or licences that leave no other choice.

<a id="sec_7_2_4"></a>

### 7.2.4 Licences and Engines

**Definition.** Licences and engines are the commercial terms and products that shape where and how a database can run.

**Purpose.** They often decide the option more than technology does.

**What it includes.** Core-based licences that rise on shared hosts. Bring-your-own-licence rules. Provider-included licences in managed services. Open-source engines with no licence fees. Migration effort from commercial to open-source engines.

**Why it is needed.** Moving a commercial engine one-to-one to the cloud can double its licence cost. Replatforming to an open-source engine costs migration effort and saves licences each year.

<a id="sec_7_2_5"></a>

### 7.2.5 Choosing per Database

**Definition.** Choosing per database is applying the options to each database in a solution.

**Purpose.** It balances operational work, control and cost for each store.

**What it includes.** Managed services for standard engines. Operators where portability or the enterprise platform matters. Self-run for licences or engines without alternatives. A record of the reasons. A review when versions or licences change.

**Why it is needed.** Mixed choices are normal. The design must show, per database, who runs failover and backups.

<a id="tbl-7-2"></a>



Table 7.2: Market examples of database operators for Kubernetes (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Database operators for Kubernetes | <span data-product="cloudnativepg">CloudNativePG</span>, <span data-product="percona-operators">Percona Operators</span>, <span data-product="vitess">Vitess</span> | Engines supported, failover model and backup features differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** In wave 3 the retailer ran its order database on a managed relational service. The merchandising database stayed on a commercial engine on dedicated hosts, and the pricing database moved to a managed open-source engine (see the worked example).

> [!WARNING]
>
> ### Common Pitfall
>
> Operators without skills. A team installs a database operator because it was quick to deploy. At the first split-brain failure nobody knows how to recover, and the team loses six hours of writes. Run databases yourself only with tested skills and runbooks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to run a standard relational database for a new solution.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Managed service | Standard engine and settings fit | Least operations; provider limits |
> | Operator on the shared Kubernetes platform | Portability matters and skills exist | Portable; team owns failures |
> | Self-run on virtual machines | Engine or licence leaves no other option | Full control; most work |

<a id="sec-file-and-object-storage"></a>

## 7.3 File and Object Storage in Solutions

Not all state lives in databases. This section describes file and object storage and how solutions use them. <a href="#fig-7-3">Figure 7.3</a> shows shared files, objects, tiers and lifecycle in one solution.



<a id="fig-7-3"></a>

![File and object storage in a solution: shared files, objects, tiers and lifecycle](../../assets/diagrams/rendered/ch07-objects.png)

*Figure 7.3: File and object storage in a solution: shared files, objects, tiers and lifecycle*



<a id="sec_7_3_1"></a>

### 7.3.1 Object Storage

**Definition.** Object storage keeps data as objects in buckets, accessed over HTTP APIs, with very high durability and scale.

**Purpose.** It is the default store for files, media, backups and data lakes.

**What it includes.** Buckets with access policies. Versioning and immutable retention. Storage tiers with different prices and access times. Lifecycle rules that move or delete objects. Replication to another region. Private endpoints for access from virtual networks (<a href="ch11-connectivity-patterns.md#sec-connectivity-patterns">Chapter 11</a>).

**Why it is needed.** Object storage is cheap and durable but has different semantics from file systems. Applications must handle eventual listing behaviour and whole-object writes.

<a id="sec_7_3_2"></a>

### 7.3.2 Managed File Shares

**Definition.** Managed file shares are provider services that offer network file systems, such as NFS or SMB, to many clients.

**Purpose.** They serve applications that need shared file system semantics.

**What it includes.** Shares mounted by virtual machines and containers. Performance tiers. Snapshots and backups. Identity integration for SMB. Zonal or regional scope.

**Why it is needed.** File shares suit legacy applications and shared working files. New applications usually use object storage, which scales better and costs less.

<a id="sec_7_3_3"></a>

### 7.3.3 Storage Tiers and Lifecycle

**Definition.** Storage tiers and lifecycle are the classes of storage by access frequency and the rules that move data between them.

**Purpose.** They keep storage costs proportional to how often data is used.

**What it includes.** Hot tiers for frequent access. Cool and archive tiers for rare access, with retrieval charges and delays. Rules by age or access. Retention rules from data governance. Deletion at the end of retention.

**Why it is needed.** Archive tiers are cheap to store and expensive or slow to read. Restores from archive need time that recovery plans must allow.

<a id="sec_7_3_4"></a>

### 7.3.4 Protecting Objects

**Definition.** Protecting objects means guarding object storage against deletion, overwriting and exposure.

**Purpose.** It prevents data loss and leaks from the most widely used store.

**What it includes.** Block public access at account level. Versioning for important buckets. Immutable retention for backups and records. Separate accounts for backup buckets. Access logging. Policy checks for public or cross-account access.

**Why it is needed.** Public buckets remain a common cause of data leaks. A landing zone guardrail that blocks public access removes the risk for most buckets at once.

<a id="sec_7_3_5"></a>

### 7.3.5 Storage near Edge and Colocation

**Definition.** Storage near edge and colocation is file and object storage that runs in stores, warehouses or colocation for local access.

**Purpose.** It serves workloads that cannot wait for, or depend on, a cloud region.

**What it includes.** Local storage on edge nodes for cached data. Object storage in colocation for large archives. Synchronization with cloud storage. Encryption and key handling away from the cloud.

**Why it is needed.** Local copies must have clear rules on which copy is authoritative. Otherwise synchronization produces conflicts that nobody resolves.

**Example.** The retailer’s image archive held about 380 TB of older product and campaign photographs, rarely read. In year 2 it moved to object storage at a European provider. The *Enterprise Cloud Strategy Handbook*, <a href="ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a> (Workload Placement Strategy), explains the move.

> [!WARNING]
>
> ### Common Pitfall
>
> The bucket that was never private. A marketing team creates a bucket for a campaign and makes it public for testing. Customer exports land in it later. Block public access by guardrail and grant exceptions per bucket.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to store large media files for a web shop.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Object storage behind a content delivery network | Most web media | Cheap, durable, fast to users |
> | Managed file share | Legacy tools need file semantics | Familiar; costs more and scales less |
> | Database blobs | Small files tightly bound to records | Simple transactions; heavy database load |

<a id="sec-data-near-compute"></a>

## 7.4 Placing Data near Compute

Distance between compute and data adds latency and transfer costs. This section describes how to place them well. <a href="#fig-7-4">Figure 7.4</a> places data near compute through zone, region, caches and replicas.



<a id="fig-7-4"></a>

![Placing data near compute: same zone, same region, caches and replicas](../../assets/diagrams/rendered/ch07-near.png)

*Figure 7.4: Placing data near compute: same zone, same region, caches and replicas*



<a id="sec_7_4_1"></a>

### 7.4.1 Latency and Round Trips

**Definition.** Latency and round trips describe the time a service waits for data and how many times it asks.

**Purpose.** They decide whether data can sit away from compute.

**What it includes.** Round-trip time between zones, regions and sites. Number of queries per request. Chatty access patterns, such as many small queries. Batching and caching to reduce round trips. Latency budgets (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>).

**Why it is needed.** A service that makes 20 queries per request cannot tolerate even a few milliseconds per query. Reduce round trips before moving data or compute.

<a id="sec_7_4_2"></a>

### 7.4.2 Data Transfer Charges

**Definition.** Data transfer charges are the fees providers charge for moving data between zones, regions, providers and the internet.

**Purpose.** They make distant data expensive as well as slow.

**What it includes.** Charges for traffic leaving a region or provider. Charges between zones at some providers. Charges for private links and gateways. Volumes from replication, backups and analytics. <a href="ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a> covers network costs.

**Why it is needed.** Transfer charges grow quietly with volume. A design that copies large data between regions every night can cost more in transfer than in storage.

<a id="sec_7_4_3"></a>

### 7.4.3 Caches

**Definition.** A cache is a fast store that keeps copies of frequently read data near the compute that reads it.

**Purpose.** It cuts latency and load on the primary store.

**What it includes.** In-memory caches as managed services or in clusters. Expiry and invalidation rules. Caches at the edge for content (<a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a>). Local caches in services. Cache misses during failover and cold start.

**Why it is needed.** Caches add consistency questions. Data that must be current, such as stock for a final sale, needs careful invalidation or no cache.

<a id="sec_7_4_4"></a>

### 7.4.4 Read Replicas

**Definition.** Read replicas are copies of a database that serve reads, updated asynchronously from the primary.

**Purpose.** They spread read load and bring data closer to distant readers.

**What it includes.** Replicas in other zones or regions. Replication lag, from milliseconds to seconds. Reads that tolerate slightly old data. Promotion of a replica to primary during recovery.

**Why it is needed.** Replicas serve reporting and search well. Reads that must see the latest write still go to the primary.

<a id="sec_7_4_5"></a>

### 7.4.5 Data Gravity

**Definition.** <span data-term="data-gravity">Data gravity</span> is the tendency of large datasets to attract the applications and services that use them.

**Purpose.** It explains why compute often moves to data rather than the other way.

**What it includes.** Large datasets that are slow and costly to move. Analytics and AI workloads that need the data. Regulatory limits on moving data. Exit plans that must move data in a stressed scenario. <a href="ch21-multi-cloud-and-portable.md#sec-portable-solutions">Chapter 21</a> covers data gravity and portability.

**Why it is needed.** Place new compute near large data unless there is a strong reason not to. Moving petabytes for a new service rarely pays.

**Example.** The order platform’s services ran in the same region and zones as the order database. A read replica in the same region fed order search and reporting, which kept about 60 % of reads off the primary.

> [!WARNING]
>
> ### Common Pitfall
>
> Data in one region, services in another. A new service runs in the second region to balance load. It queries the database in the first region 15 times per request and misses its latency budget by a second. Place compute with its data.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to serve readers far from the primary database.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Read replica near the readers | Reads tolerate some lag | Fast reads; replication lag and cost |
> | Cache near the readers | Data changes rarely | Cheap and fast; invalidation needed |
> | Readers call the primary | Reads must be current | Consistent; latency and transfer costs |

<a id="sec-state-during-failover"></a>

## 7.5 State during Failover

Failover moves service from a failed copy to a healthy one. State makes this hard. This section describes how to keep data correct through failover. <a href="#fig-7-5">Figure 7.5</a> shows the three conditions for state during failover.



<a id="fig-7-5"></a>

![State during failover: exactly one writer, known data loss, verified consistency](../../assets/diagrams/rendered/ch07-failover.png)

*Figure 7.5: State during failover: exactly one writer, known data loss, verified consistency*



<a id="sec_7_5_1"></a>

### 7.5.1 Synchronous and Asynchronous Replication

**Definition.** Synchronous replication confirms a write only when copies have it; asynchronous replication confirms first and copies later.

**Purpose.** It decides how much data a failover can lose.

**What it includes.** Synchronous replication between zones, with no data loss on zone failure. Asynchronous replication between regions, with loss of the last seconds or minutes. Latency added by synchronous writes. The RPO of each store (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>).

**Why it is needed.** Synchronous replication across regions adds latency to every write. Most designs use it within a region and asynchronous replication between regions.

<a id="sec_7_5_2"></a>

### 7.5.2 One Writer at a Time

**Definition.** One writer at a time is the rule that only one copy of a dataset accepts writes after a failover.

**Purpose.** It prevents split-brain, where two copies diverge.

**What it includes.** Fencing of the old primary: stopping it from accepting writes. Leases or quorum mechanisms. Failover tools that enforce one primary. Manual steps that confirm the old primary is down. DNS and connection changes to the new primary.

**Why it is needed.** Split-brain is worse than downtime, because merging diverged data is slow and error-prone. Failover designs must make two writers impossible.

<a id="sec_7_5_3"></a>

### 7.5.3 Data Loss Within the RPO

**Definition.** Data loss within the RPO is the expected loss of recent writes when failing over to an asynchronous copy.

**Purpose.** It makes the loss a planned, bounded outcome.

**What it includes.** Measured replication lag. Monitoring that alerts when lag exceeds the RPO. Business processes that can re-create lost writes, such as order confirmations to customers. Reconciliation with other systems, such as payments.

**Why it is needed.** A failover with five minutes of loss is acceptable only when the business knows how to handle those five minutes. Payments taken but orders lost need a reconciliation process.

<a id="sec_7_5_4"></a>

### 7.5.4 Consistency across Stores

**Definition.** Consistency across stores is the agreement between several stores after a failover, such as orders, payments and stock.

**Purpose.** It keeps related data from contradicting itself after recovery.

**What it includes.** Stores that replicate at different lags. Events in streams that may be ahead of or behind databases. Reconciliation jobs that compare stores. Idempotent processing so that replays do not duplicate.

**Why it is needed.** Each store may recover to a different point. Reconciliation after failover is part of the design, not an afterthought.

<a id="sec_7_5_5"></a>

### 7.5.5 Failback

**Definition.** Failback is returning service to the original location after it recovers.

**Purpose.** It completes recovery without a second outage.

**What it includes.** Resynchronizing data back to the original location. Planned timing, usually at low load. The same one-writer rules as failover. Tests of failback as well as failover. A decision on whether to fail back at all.

**Why it is needed.** Failback is often harder than failover, because it is planned less. Some teams stay in the recovery location until a planned window.

**Example.** The order database replicated synchronously to a standby in another zone and asynchronously to the second region. Measured lag to the second region stayed under 20 seconds, well within the 5-minute RPO.

> [!WARNING]
>
> ### Common Pitfall
>
> Two primaries after a network split. A failover script promotes the replica while the old primary still runs behind a broken link. Both accept orders for 40 minutes. Fence the old primary before promoting a new one.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how failover of a regional database is triggered.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Manual decision with automated steps | Regional failover with data loss to accept | Human judgement on a rare, costly step; slower |
> | Fully automatic | Zone failover within a region | Fast; risk of false failovers |
> | Automatic with a human confirmation step | Teams with tested runbooks | Fast and controlled; needs on-call availability |

<a id="sec-pricing-database-to-managed"></a>

## 7.6 Worked Example — Moving the Pricing Database to a Managed Service

**Context and constraints.** The retailer’s pricing and promotions database was one of its two largest database clusters. It ran a commercial engine on a two-node cluster in the primary data centre, with about 4 TB of data and 340 stored procedures. A one-to-one move to cloud hosts would have doubled its licence cost (the *Enterprise Cloud Strategy Handbook*, <a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a> (Business Cases, Contracts and Licensing)). Prices fed every store and the web shop, and stores held 72 hours of scheduled prices locally (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>).

**Approach.** The architect compared three options in wave 3. A two-week proof converted the schema and the 40 most used procedures.

<a id="tbl-7-3"></a>



Table 7.3: Options for the retailer’s pricing database

| Option | Licence cost | Effort | Main risk |
|:---|:---|:---|:---|
| Commercial engine on dedicated hosts | Unchanged | Low | Licence renewal terms |
| Commercial engine as a managed service | Higher | Low | Licence included at a premium |
| Open-source engine as a managed service | None | High: procedures rewritten | Differences in behaviour |



**Decisions.** The team chose the managed open-source engine with a standby in another zone and a replica in the second region. Procedures moved into a pricing service where possible; 90 stayed as database functions. Data moved with change data capture, and the cut-over happened at night with stores working from their local prices. <a href="#fig-7-6">Figure 7.6</a> follows pricing to a managed engine and the time zone fault found in rehearsal.



<a id="fig-7-6"></a>

![Moving pricing to a managed open-source engine. Dashed arrows: the time zone fault found in rehearsal and its fix](../../assets/diagrams/rendered/ch07-pricing.png)

*Figure 7.6: Moving pricing to a managed open-source engine. Dashed arrows: the time zone fault found in rehearsal and its fix*



**Failure scenario.** In the first cut-over rehearsal, promotions in two countries started an hour early. The old engine stored local times without a time zone, and the conversion assumed one zone for all nine countries. Times were stored with zones, and rehearsal checks compared each country’s promotion schedule with the source.

**Outcome.** The second rehearsal and the cut-over passed. Licence costs of about EUR 450,000 a year stopped, and the database team stopped patching and failover drills for the cluster. Store price updates continued within 15 minutes throughout.

> [!NOTE]
>
> ### Review Checklist — Storage and Stateful Workloads
>
> - □ Each component’s state has a store chosen by access pattern and durability.
> - □ Storage classes on the platform state what they survive and how they are backed up.
> - □ Critical snapshots go to a separate account with immutable retention.
> - □ Managed databases are the default; operators and self-run databases have recorded reasons.
> - □ Object storage blocks public access by guardrail.
> - □ Compute runs near its data, with caches or replicas for distant readers.
> - □ Failover enforces one writer and accepts loss only within the RPO.
> - □ Reconciliation across stores follows every failover.

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- Block, file and object storage serve different needs; zonal storage ties workloads to a zone.
- Managed databases remove most operational work; operators and self-run databases need skills and reasons.
- Object storage is the default for files, media and backups, protected by guardrails and immutability.
- Data near compute saves latency and transfer charges; caches and replicas serve distant readers.
- Failover must allow exactly one writer and handle the data loss the RPO accepts.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  Which of your stateful workloads would be stuck in a failed zone?
2.  Who runs failover for each of your databases, and when was it last tested?
3.  Which commercial database licences would change if you moved to a managed open-source engine?
4.  Where do your services query data in another region?
5.  What happens to payments taken in the minutes your order database might lose?

<a id="sec_7_8"></a>

## 7.8 Further Reading

- *Data Architecture Handbook*, [Chapter 4](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch04-storage-architecture.md#sec-storage-architecture) (Storage Architecture): storage types and tiers.
- *Data Architecture Handbook*, [Chapter 3](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch03-choosing-data-stores.md#sec-choosing-data-stores) (Choosing Data Stores): choosing engines by access pattern.
- *Data Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery) (Backup, Restore and Disaster Recovery): backup and recovery of data stores.
- *Data Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems) (Distributed Data Systems): replication and consistency.

---

← [6. Kubernetes Platform Architecture](ch06-kubernetes-platform-architecture.md) · [Contents](../../README.md) · [8. Infrastructure for AI: Accelerators and Agent Sandboxes](ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md) →
