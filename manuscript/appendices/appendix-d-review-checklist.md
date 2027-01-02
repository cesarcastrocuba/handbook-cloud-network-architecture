← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — Solution Infrastructure Review Checklist

This appendix turns the review checks of the chapters into one checklist. It serves three kinds of review: of a new solution’s infrastructure design, of a change to a running solution, and of a solution’s resilience, cost and security over time. D.1 decides how deep a review should be. The sections after it collect the checks of each part of the book. The last section lists the sentences at which an experienced reviewer asks again.

**How to use it.** Choose the parts that fit the occasion. Ask for evidence, not confirmation: a load test report, a failover record, a flow log, a cost estimate, a policy in code. Tick a check only when the evidence exists. Close with at most five findings, each with a reason, an owner and a date.

**Who reviews.** Someone who did not design it. A network architect reviews connectivity and traffic, a platform engineer reviews clusters, a security architect reviews identity and exposure, and a resilience lead reviews recovery. Enterprise choices, such as providers, landing zones and tiers, are reviewed with the checklists of the *Enterprise Cloud Strategy Handbook*; infrastructure code with those of the *Infrastructure Engineering Handbook*.

<a id="sec_d_1"></a>

## D.1 Occasion and Depth

<a id="tbl-d-1"></a>



Table D.1: Occasion and depth of a review

| Occasion | Parts | Duration |
|:---|:---|:---|
| New solution design before build | D.2, then all parts | One day with the solution team |
| Choice of compute, cluster or storage platform | D.3 | Half a day |
| New network path, entry point or mesh | D.4 | Half a day with the network lead |
| Before a known peak or a first failover test | D.5 (Chapters <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">15</a>–<a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">17</a>) | Half a day |
| Cost review or unexpected bill | D.5 (<a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a>) | Two hours with the finance partner |
| Migration wave or retirement | D.6 (Chapters <a href="../chapters/ch20-migrating-workloads.md#sec-workload-migration">20</a> and <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">23</a>) | Half a day per wave |
| Yearly review of a tier 1 solution | D.5, then the weakest part | One day |



<a id="sec_d_2"></a>

## D.2 Part I: Foundations

**<a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>: Cloud and Network Architecture Foundations.**

<a id="tbl-d-2"></a>



Table D.2: Review checks from Chapter 1

| Check | Done |
|:---|:---|
| Each large or critical solution has a named owner of its infrastructure design. | □ |
| The design applies enterprise choices and raises exceptions where they do not fit. | □ |
| Placement, network, traffic, resilience, security and cost views share one component list. | □ |
| The design starts from the landing zone documentation and its guardrails. | □ |
| Hard-to-reverse and contested decisions have records with options and consequences. | □ |
| Decisions that can be tested are checked automatically. | □ |
| Risky assumptions are tested with short spikes before the design commits. | □ |
| Views and records are updated with changes and reviewed yearly. | □ |



**<a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>: Infrastructure Requirements.**

<a id="tbl-d-3"></a>



Table D.3: Review checks from Chapter 2

| Check | Done |
|:---|:---|
| Every quality target has a number, a measurement and a source. | □ |
| Availability is measured from the user’s side. | □ |
| Recovery objectives exist for each data store as well as the service. | □ |
| Load models start from business volumes and include peaks and growth. | □ |
| Latency budgets divide end-to-end targets among the steps of the path. | □ |
| Targets cover degraded paths, such as backup links and recovery regions. | □ |
| Residency covers backups, logs, replicas and support access. | □ |
| Each requirement has a test, and targets are monitored after go-live. | □ |



**<a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a>: Cloud Service Models and Building Blocks.**

<a id="tbl-d-4"></a>



Table D.4: Review checks from Chapter 3

| Check | Done |
|:---|:---|
| Each component’s service model is chosen and recorded. | □ |
| The highest level that meets requirements and constraints is the default. | □ |
| Every region in the design offers the services the design uses. | □ |
| Production services use the number of zones their availability target needs. | □ |
| A responsibility matrix names an owner for each customer-side task. | □ |
| Fixed limits shape the design, and adjustable quotas are raised ahead of need. | □ |
| Quotas in the recovery region match the primary’s peak. | □ |
| Provider retirement and version end-of-life dates are tracked per solution. | □ |



**<a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>: Reference Architectures and Well-Architected Reviews.**

<a id="tbl-d-5"></a>



Table D.5: Review checks from Chapter 4

| Check | Done |
|:---|:---|
| Enterprise reference designs exist for the most common solution types, with owners. | □ |
| Solutions record their differences from the reference they started from. | □ |
| Reviews cover every pillar, with enterprise questions for hybrid, network and exit concerns. | □ |
| Reviews use evidence and an outside facilitator. | □ |
| Findings are rated, owned, scheduled and verified with evidence. | □ |
| Testable design rules run as fitness functions with owners and modes. | □ |
| Unfixed risks are accepted openly with an expiry date. | □ |
| Findings that recur across reviews are fixed upstream in references or platforms. | □ |



<a id="sec_d_3"></a>

## D.3 Part II: Compute and Storage

**<a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a>: Choosing Compute.**

<a id="tbl-d-6"></a>



Table D.6: Review checks from Chapter 5

| Check | Done |
|:---|:---|
| Each workload’s compute option follows the decision questions and is recorded. | □ |
| Virtual machines run from images in scaling groups and are replaced, not repaired. | □ |
| Bare metal and dedicated hosts have licence or hardware reasons. | □ |
| Small and variable services use serverless containers rather than dedicated clusters. | □ |
| Functions handle short, event-driven tasks and avoid long chains. | □ |
| Untrusted code runs in sandboxed runtimes or microVMs. | □ |
| The number of compute platforms is small and reviewed. | □ |
| Spot capacity has a fallback for work with deadlines. | □ |



**<a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">Chapter 6</a>: Kubernetes Platform Architecture.**

<a id="tbl-d-7"></a>



Table D.7: Review checks from Chapter 6

| Check | Done |
|:---|:---|
| The Kubernetes platform has an owner, users and a roadmap. | □ |
| Cluster boundaries follow failure, security and lifecycle needs. | □ |
| Control planes are provider-managed in the cloud unless a reason is recorded. | □ |
| Clusters are managed as a fleet from one source of configuration. | □ |
| Upgrades run in staged rings on a regular schedule. | □ |
| Namespaces have quotas, default-deny network policies and scoped roles. | □ |
| Admission policies reject workloads without requests, limits or approved images. | □ |
| Teams that do not need Kubernetes features use higher-level services. | □ |



**<a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-storage-and-state">Chapter 7</a>: Storage and Stateful Workloads.**

<a id="tbl-d-8"></a>



Table D.8: Review checks from Chapter 7

| Check | Done |
|:---|:---|
| Each component’s state has a store chosen by access pattern and durability. | □ |
| Storage classes on the platform state what they survive and how they are backed up. | □ |
| Critical snapshots go to a separate account with immutable retention. | □ |
| Managed databases are the default; operators and self-run databases have recorded reasons. | □ |
| Object storage blocks public access by guardrail. | □ |
| Compute runs near its data, with caches or replicas for distant readers. | □ |
| Failover enforces one writer and accepts loss only within the RPO. | □ |
| Reconciliation across stores follows every failover. | □ |



**<a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a>: Infrastructure for AI: Accelerators and Agent Sandboxes.**

<a id="tbl-d-9"></a>



Table D.9: Review checks from Chapter 8

| Check | Done |
|:---|:---|
| Accelerator needs have quotas, reservations or fallbacks for peaks. | □ |
| Inference hardware is sized to the model and traffic. | □ |
| Managed model services are used unless control or volume justify self-serving. | □ |
| The model gateway runs in two regions with fallback routes. | □ |
| Agents run with scoped workload identities and per-session tokens. | □ |
| Agent egress is limited to listed destinations. | □ |
| Generated code runs in sandboxes matched to its risk, with limits and destruction after use. | □ |
| AI costs are tracked per use case and reviewed with model size in mind. | □ |



**<a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">Chapter 9</a>: Hybrid and Edge Solutions.**

<a id="tbl-d-10"></a>



Table D.10: Review checks from Chapter 9

| Check | Done |
|:---|:---|
| Only functions that must survive network loss, or need low latency, run at the edge. | □ |
| Each offline function has a stated time and business limit. | □ |
| Identity works offline for the functions that must continue. | □ |
| Local queues are durable, sized for the maximum offline time and drained gradually. | □ |
| Conflict rules exist for every kind of data changed at both ends. | □ |
| Sites are configured from desired state in code, with zero-touch provisioning. | □ |
| Changes, including models, roll through rings with health checks. | □ |
| Network-off tests run longer than the design limit. | □ |



<a id="sec_d_4"></a>

## D.4 Part III: Network Design

**<a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">Chapter 10</a>: Virtual and Data Centre Network Design.**

<a id="tbl-d-11"></a>



Table D.11: Review checks from Chapter 10

| Check | Done |
|:---|:---|
| Solution ranges come from the enterprise address plan and are recorded. | □ |
| Subnets follow tiers and zones and are sized for growth and platform consumption. | □ |
| Pod addressing uses non-routed ranges or IPv6 unless direct reach is needed. | □ |
| Spokes connect through the regional hub; external links go through the hub. | □ |
| Shared network services run once in the hub and appear in resilience views. | □ |
| Public entry points are few, recorded and behind web protection. | □ |
| Security rules use groups or tags rather than addresses. | □ |
| Data centre and colocation fabrics use spine-leaf with EVPN and VXLAN, managed from intent. | □ |



**<a href="../chapters/ch11-connectivity-patterns.md#sec-connectivity-patterns">Chapter 11</a>: Connectivity Patterns.**

<a id="tbl-d-12"></a>



Table D.12: Review checks from Chapter 11

| Check | Done |
|:---|:---|
| Spokes connect through the hub; direct peerings are recorded exceptions. | □ |
| Managed services are reached by private endpoints with public access disabled. | □ |
| Private DNS zones are linked in every region and network that needs them. | □ |
| Endpoint policies prevent access to resources outside the enterprise. | □ |
| Partners reach functions through APIs unless network access is justified and time-boxed. | □ |
| Users reach applications through zero trust access with per-application policies. | □ |
| Administrators use privileged access management rather than a general VPN. | □ |
| Dedicated links have diverse paths, encryption, and capacity for one path failing. | □ |



**<a href="../chapters/ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>: Load Balancing and Traffic Management.**

<a id="tbl-d-13"></a>



Table D.13: Review checks from Chapter 12

| Check | Done |
|:---|:---|
| Each layer of the traffic path has one documented job and owner. | □ |
| Readiness checks test what each instance needs to serve, not the whole system. | □ |
| Multi-region solutions have a global entry that does not depend on manual DNS changes. | □ |
| Traffic for writing paths moves only after the database is ready. | □ |
| Cluster entry uses standard resources; controller-specific features are recorded. | □ |
| External APIs go through an API gateway in every region that serves traffic. | □ |
| Timeouts decrease from the outside in, and only one layer retries. | □ |
| Rate limits and load shedding protect shared services; capacity is raised before known peaks. | □ |



**<a href="../chapters/ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a>: DNS, CDN and Edge Delivery.**

<a id="tbl-d-14"></a>



Table D.14: Review checks from Chapter 13

| Check | Done |
|:---|:---|
| Public DNS is hosted on a resilient service and monitored from outside. | □ |
| Private resolvers and forwarding exist in more than one region. | □ |
| Every name a solution depends on is listed in its design. | □ |
| Cache keys include only what changes content, and include everything that does. | □ |
| Assets use versioned names; purges are narrow and avoided before peaks. | □ |
| Web firewall and DDoS protection cover every internet-facing entry point. | □ |
| Origins accept traffic only from the edge. | □ |
| Edge functions hold no business rules and deploy through reviewed pipelines. | □ |



**<a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a>: Service-to-Service Networking.**

<a id="tbl-d-15"></a>



Table D.15: Review checks from Chapter 14

| Check | Done |
|:---|:---|
| East-west traffic is denied by default and allowed per call path. | □ |
| Service-to-service traffic handling customer data uses mutual TLS with workload identities. | □ |
| Mesh features are adopted one at a time, and each function’s layer is documented. | □ |
| Network policies come from observed flows and are checked against the design. | □ |
| Discovery uses names, and clients respect time-to-live values. | □ |
| Egress is limited to destinations the design needs. | □ |
| Policies are deployed with the services they protect. | □ |
| Flow checks before strict modes cover monthly and quarterly jobs. | □ |



<a id="sec_d_5"></a>

## D.5 Part IV: Quality Attributes

**<a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">Chapter 15</a>: Availability and Multi-Zone Design.**

<a id="tbl-d-16"></a>



Table D.16: Review checks from Chapter 15

| Check | Done |
|:---|:---|
| Each solution’s tier states which failure domains it must survive. | □ |
| Every component in the request path is checked for zonal or regional placement. | □ |
| Surviving zones can carry peak load without launching new capacity. | □ |
| Dependencies are traced from flows and configuration, not only from diagrams. | □ |
| Shared platform outages leave solutions running, if not changing. | □ |
| Liveness checks test the process; readiness checks test what the instance needs. | □ |
| Availability targets are backed by a calculation that includes every dependency. | □ |
| Zone failure tests run regularly, and their findings are fixed. | □ |



**<a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>: Disaster Recovery and Multi-Region Architecture.**

<a id="tbl-d-17"></a>



Table D.17: Review checks from Chapter 16

| Check | Done |
|:---|:---|
| Each solution has recovery objectives per scenario, derived from business tolerance. | □ |
| Topologies are chosen per component and checked against objectives. | □ |
| Identity, DNS, certificates and partner paths are part of the recovery design. | □ |
| Immutable copies live in a separate organization that production credentials cannot reach. | □ |
| Code, images, secrets and pipelines needed for a rebuild are in the vault. | □ |
| Every data store, including queues and indexes, has a replication or rebuild decision. | □ |
| Replication lag is measured at peak and alerted against the recovery point. | □ |
| Restores run monthly, failovers twice a year and rebuilds yearly, with results fed back. | □ |



**<a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">Chapter 17</a>: Performance, Capacity and Observability.**

<a id="tbl-d-18"></a>



Table D.18: Review checks from Chapter 17

| Check | Done |
|:---|:---|
| Capacity comes from a load model of the peak, built from business volumes and telemetry. | □ |
| Headroom covers the loss of a zone, forecast error and spikes. | □ |
| Known peaks are met by scaling in advance; autoscaling covers the rest. | □ |
| Scaling signals match what limits each service. | □ |
| Quotas, connections, ports and addresses are monitored with alerts before limits. | □ |
| Load tests include external paths and egress, not only the solution’s own services. | □ |
| Monitoring starts from the user’s view and explains it with service and resource signals. | □ |
| Telemetry flows through one pipeline, with retention, sampling and availability in every region. | □ |



**<a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a>: Cost-Aware Infrastructure Design.**

<a id="tbl-d-19"></a>



Table D.19: Review checks from Chapter 18

| Check | Done |
|:---|:---|
| Each design names its top cost drivers and a unit cost target. | □ |
| Costs are allocated to solutions, and teams see their own costs regularly. | □ |
| Main data flows show volumes and the charges they cause. | □ |
| Storage traffic uses private or gateway endpoints, not NAT. | □ |
| Internal calls prefer the same zone, with balance and fallback. | □ |
| Resources are rightsized from measured use before commitments are bought. | □ |
| Cost estimates appear in pull requests, with thresholds for approval. | □ |
| Cost anomalies are detected daily. | □ |



**<a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a>: Identity, Access and Security by Design.**

<a id="tbl-d-20"></a>



Table D.20: Review checks from Chapter 19

| Check | Done |
|:---|:---|
| People, workloads and agents each have their own identities from trusted sources. | □ |
| Workloads use workload identities; stored keys are exceptions with rotation. | □ |
| Roles are defined per task in the design, with just-in-time elevation for admin work. | □ |
| Guardrails deny dangerous actions regardless of role permissions. | □ |
| Services are private by default, with a short list of designed entry points. | □ |
| Keys for tier 1 data are customer-managed, replicated and tested in recovery. | □ |
| Agents act through designed actions, with approval for changes above a threshold. | □ |
| Agent identities are never members of human groups, and every action is logged. | □ |



<a id="sec_d_6"></a>

## D.6 Part V: Delivery and Transition

**<a href="../chapters/ch20-migrating-workloads.md#sec-workload-migration">Chapter 20</a>: Migrating Workloads.**

<a id="tbl-d-21"></a>



Table D.21: Review checks from Chapter 20

| Check | Done |
|:---|:---|
| Each component has a migration pattern and a follow-up plan where it was rehosted. | □ |
| The cutover runbook has timed steps, owners, a point of no return and rollback criteria. | □ |
| Rehearsals include a rollback. | □ |
| Data moves by continuous replication with schema changes frozen. | □ |
| Data is verified by counts, checksums and business checks. | □ |
| DNS lifetimes are lowered in advance and callers use names, not addresses. | □ |
| Callers are found from flow logs over at least a month, split by host and account. | □ |
| The old system becomes read-only at cutover. | □ |



**<a href="../chapters/ch21-multi-cloud-and-portable.md#sec-portable-solutions">Chapter 21</a>: Multi-Cloud and Portable Solutions.**

<a id="tbl-d-22"></a>



Table D.22: Review checks from Chapter 21

| Check | Done |
|:---|:---|
| Each solution records why it uses one provider or several. | □ |
| Portability is decided per layer, with the cost priced against the risk. | □ |
| Important data is kept in open formats and engines where exit plans require it. | □ |
| Kubernetes workloads are provider-neutral; integrations sit in replaceable modules. | □ |
| Work runs near data, and only results or features cross providers. | □ |
| A second provider has a landing zone, guardrails and operations before workloads arrive. | □ |
| Data copied between providers stays within permitted locations. | □ |
| A real workload is moved periodically as portability evidence. | □ |



**<a href="../chapters/ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a>: Documenting Infrastructure Architecture.**

<a id="tbl-d-23"></a>



Table D.23: Review checks from Chapter 22

| Check | Done |
|:---|:---|
| Each solution has a small set of views for named readers. | □ |
| Diagrams follow shared conventions with legends, dates and owners. | □ |
| Views of what exists are generated from code, accounts and inventories. | □ |
| Intent and reality are compared regularly, and drift goes to owners. | □ |
| Significant infrastructure decisions and exceptions have decision records. | □ |
| Runbooks use commands, link to the design and are tested in drills. | □ |
| Documents live with the code and change in the same reviews. | □ |
| Pipeline checks warn on broken links and stale review dates. | □ |



**<a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">Chapter 23</a>: Evolving Cloud Solutions.**

<a id="tbl-d-24"></a>



Table D.24: Review checks from Chapter 23

| Check | Done |
|:---|:---|
| Solutions modernize in small steps measured against their quality targets. | □ |
| Versions are upgraded on a calendar, within support windows. | □ |
| Infrastructure debt has a register and a share of team capacity. | □ |
| Retirement follows stages: find dependents, notify, read-only, stop, remove, clean up. | □ |
| Partners receive new addresses, certificates and protocols with every notice. | □ |
| Solutions have carbon per unit targets alongside unit costs. | □ |
| New services enter through trials with exit criteria, then modules and guardrails. | □ |
| Tier 1 solutions have yearly and triggered reviews, with findings tracked to closure. | □ |



<a id="sec_d_7"></a>

## D.7 Sentences That Call for a Second Question

<a id="tbl-d-25"></a>



Table D.25: Sentences that call for a second question

| Sentence heard | Second question |
|:---|:---|
| “It runs in three zones.” | Which resources, routes and dependencies live in only one of them? |
| “We can fail over to the other region.” | When was it last done, how long did it take, and what failed? |
| “Autoscaling will handle the peak.” | How long does it take, and which quota, address or port limit stops it? |
| “The database is private.” | Is public access disabled, and do names resolve privately in every region? |
| “The backups are immutable.” | Could an administrator of production delete them, and where are the keys? |
| “The health check is green.” | What does it test, and what does it ignore? |
| “It is portable, it runs on Kubernetes.” | Which storage, identity and balancer integrations would have to change? |
| “The diagram shows it.” | Was the diagram generated from the accounts, or drawn from memory? |
| “The agent is read-only.” | Which roles and groups does its identity have, and who checked? |
| “Cost went up.” | Per order or per request, what happened, and which flow caused it? |

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
