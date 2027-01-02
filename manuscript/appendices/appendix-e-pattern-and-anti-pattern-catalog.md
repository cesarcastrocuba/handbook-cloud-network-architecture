← [Appendix D — Solution Infrastructure Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalog names the recurring solutions and mistakes of the book. Patterns are approaches that worked for the retailer and that the chapters recommend. Anti-patterns are the Common Pitfalls of the sections, each with the remedy the section gives. Names make them easier to discuss in reviews.

<a id="sec_e_1"></a>

## E.1 Foundation Patterns

<a id="tbl-e-1"></a>



Table E.1: Foundation Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Six views, recorded decisions | Designs that reviewers cannot check | A small set of views for named readers and a decision record for each significant choice | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-decisions-and-records">1.4</a>, <a href="../chapters/ch22-documenting-infrastructure.md#sec_22_7">22.7</a> |
| Measurable infrastructure requirements | Targets such as “highly available” that no test can fail | Targets with numbers, conditions and tests, derived from business impact | <a href="../chapters/ch02-infrastructure-requirements.md#sec-quality-attributes">2.1</a> |
| Latency budget per hop | Response times that nobody owns | The page or call budget divided between edge, network, services and data | <a href="../chapters/ch02-infrastructure-requirements.md#sec-latency-budgets">2.3</a> |
| Responsibility matrix per service | Tasks that fall between provider and team | Service by task table with an owner for every cell, restore tests included | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-shared-responsibility">3.3</a> |
| Reference design plus fitness functions | Each team reinvents the same infrastructure | Enterprise reference designs with automated checks that block, warn or report | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-fitness-functions">4.4</a> |



<a id="sec_e_2"></a>

## E.2 Compute and Storage Patterns

<a id="tbl-e-2"></a>



Table E.2: Compute and Storage Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Short list of compute platforms | Every team chooses its own runtime | A few approved platforms with a calibration of typical workloads | <a href="../chapters/ch05-choosing-compute.md#sec-compute-decision-method">5.5</a> |
| Few shared clusters in rings | Dozens of clusters to upgrade | Shared clusters per environment and region, upgraded in rings, with requests and quotas enforced | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-multi-cluster-and-fleets">6.2</a> |
| Storage classes by failure domain | Volumes that fail with their zone | Zonal and regional classes, snapshots to a separate account, immutable for a set period | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-volumes-and-persistent-storage">7.1</a> |
| Sandbox per agent session | Agent-generated code with broad reach | A microVM or sandbox per session, egress through a gateway, per-session tokens | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-agent-runtimes">8.3</a>, <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-agent-sandboxes">8.4</a> |
| Store that works offline | Stores stopped by a wide-area outage | Local services, local token validation and queues that catch up, tested longer than the design limit | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-kubernetes-at-the-edge">9.2</a>, <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-disconnected-operation">9.3</a> |



<a id="sec_e_3"></a>

## E.3 Network Design Patterns

<a id="tbl-e-3"></a>



Table E.3: Network Design Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Non-routed pod ranges | Clusters that exhaust routable addresses | Pod ranges outside the routed plan, nodes and entries on routable subnets | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-networks-and-subnets">10.1</a>, <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-address-plans">10.5</a> |
| Private by endpoint, public off | Managed services reachable from the internet | Private endpoints with private DNS in every region and public access disabled by guardrail | <a href="../chapters/ch11-connectivity-patterns.md#sec-private-endpoints">11.2</a> |
| Step-wise traffic shift | Region moves that overload the receiving side | Global entry, pre-scaling and weights in steps after the data is ready | <a href="../chapters/ch12-load-balancing.md#sec-traffic-shaping">12.5</a> |
| Lean cache key | Low hit ratios and overloaded origins | Keys with only what changes content, versioned assets, origin locked to the edge | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-anycast-global-delivery">13.2</a>, <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-content-delivery-networks">13.3</a> |
| Flows before policies | Network policies that break real calls | Flow logs over at least a month, then default deny and strict mutual TLS per namespace | <a href="../chapters/ch14-service-to-service-networking.md#sec-network-policies">14.5</a>, <a href="../chapters/ch14-service-to-service-networking.md#sec_14_7">14.7</a> |



<a id="sec_e_4"></a>

## E.4 Quality Attribute Patterns

<a id="tbl-e-4"></a>



Table E.4: Quality Attribute Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Dependency trace | Single-zone resources hidden in multi-zone designs | Walk the request path with flows and configuration; zone isolation game days | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-single-zone-in-multi-zone">15.6</a> |
| Warm standby with tested runbook | Regional recovery measured in many hours | A smaller running copy, scaled up by commands, tested twice a year | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-recovery-topologies">16.2</a> |
| Rebuild from the vault | Recovery from attacks that reach production | Code, signed images, data and keys in a separate organization; yearly rebuild exercise | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-rebuilding-after-attack">16.6</a> |
| Load model from business volumes | Capacity planned from averages | Calls and writes per business event, peak factors and headroom, egress included in tests | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-sizing-and-load-models">17.1</a> |
| Flows with volumes and charges | Transfer charges nobody can explain | Data paths with volumes and costs in the network view; storage endpoints; zone-local reads | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-transfer-and-network-charges">18.3</a> |
| Designed actions for agents | Agents with broad cloud permissions | An actions service with limits and approvals; agent identities outside human groups | <a href="../chapters/ch19-identity-access-and-security.md#sec-agent-permissions">19.5</a> |



<a id="sec_e_5"></a>

## E.5 Delivery and Transition Patterns

<a id="tbl-e-5"></a>



Table E.5: Delivery and Transition Patterns

| Pattern | Problem it solves | Solution in brief | Section |
|:---|:---|:---|:---|
| Read-only at cutover | Forgotten callers writing to the old system | The old system becomes read-only when names switch, so missed callers fail loudly | <a href="../chapters/ch20-migrating-workloads.md#sec-migrating-networks">20.4</a>, <a href="../chapters/ch20-migrating-workloads.md#sec-replenishment-cutover">20.6</a> |
| Results across providers | Raw data moved between clouds | Work runs near data; features or results cross providers | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec_21_7">21.7</a> |
| One model, many views | Hand-drawn diagrams that disagree with the accounts | Views generated from code, inventories and flows, with a weekly drift report | <a href="../chapters/ch22-documenting-infrastructure.md#sec-generated-diagrams">22.2</a> |
| Retirement in stages | Old infrastructure that nobody dares to switch off | Find dependents, notify partners with new addresses, read-only, stop, remove, clean up | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-retiring-infrastructure">23.2</a>, <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-retiring-last-vms">23.6</a> |
| Trial with exit criteria | New services adopted by accident | Time-boxed trials, then a module and guardrails, or a recorded stop | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-adopting-new-services">23.4</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part I — Foundations

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns from Chapters 1–4

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| Designing the enterprise again | A solution architect chooses a new provider for one service because its managed queue looks better. | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-what-this-architect-decides">1.1</a> |
| One diagram for every audience | A crowded diagram shows networks, traffic, security zones and costs together. | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-views-of-infrastructure">1.2</a> |
| Building beside the landing zone | A team creates its own accounts with a card payment to move faster. | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-building-on-the-landing-zone">1.3</a> |
| Records written after the fact | A team writes decision records a month after go-live to pass an audit. | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-decisions-and-records">1.4</a> |
| Skipping the prototype | A design assumes that a managed queue keeps order under load. | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-working-method">1.5</a> |
| Requirements as adjectives | A design document asks for a “highly available, scalable and secure” platform. | <a href="../chapters/ch02-infrastructure-requirements.md#sec-quality-attributes">2.1</a> |
| Forgetting the recovery load | A design sizes the link to the second region for normal replication. | <a href="../chapters/ch02-infrastructure-requirements.md#sec-capacity-and-growth">2.2</a> |
| Budgets only for the happy path | Store stock lookups meet their target on fibre. | <a href="../chapters/ch02-infrastructure-requirements.md#sec-latency-budgets">2.3</a> |
| Residency for the database only | A design keeps order data in EU regions. | <a href="../chapters/ch02-infrastructure-requirements.md#sec-compliance-and-residency">2.4</a> |
| Tests that cannot fail | A recovery test restores a database into an empty environment and calls it a success. | <a href="../chapters/ch02-infrastructure-requirements.md#sec-requirements-into-tests">2.5</a> |
| Lifting and shifting forever | A team moves virtual machines to IaaS as a first step and never takes a second. | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-service-models">3.1</a> |
| Assuming a service exists everywhere | A design uses a managed service in the primary region. | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-regions-zones-edge">3.2</a> |
| Managed means done | A team uses a managed cache and assumes the provider backs it up. | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-shared-responsibility">3.3</a> |
| Scaling into a wall | A promotion drives traffic up and the autoscaler requests more instances. | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-limits-and-quotas">3.4</a> |
| Self-running for portability | A team runs its own database cluster on virtual machines to avoid lock-in. | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-choosing-abstraction">3.5</a> |
| The copied provider diagram | A team copies a provider’s reference architecture for a web application. | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-architectures">4.1</a> |
| Reviewing one pillar only | A team reviews its platform for security and reliability. | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-well-architected-frameworks">4.2</a> |
| Self-review with friendly questions | A team facilitates its own review and rates every finding low. | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-running-a-review">4.3</a> |
| Checks nobody owns | A team adds 60 checks in one month. | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-fitness-functions">4.4</a> |
| The perpetual backlog | A review finds a single-zone dependency rated high. | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-findings-to-improvements">4.5</a> |



<a id="sec_e_7"></a>

## E.7 Anti-Patterns in Part II — Compute and Storage

<a id="tbl-e-7"></a>



Table E.7: Anti-patterns from Chapters 5–9

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| Pets in the cloud | A team migrates servers and keeps patching them by hand. | <a href="../chapters/ch05-choosing-compute.md#sec-virtual-machines-and-bare-metal">5.1</a> |
| Kubernetes for everything | A team with four small services builds its own cluster. | <a href="../chapters/ch05-choosing-compute.md#sec-containers-and-managed-services">5.2</a> |
| The function chain | A team builds checkout as 14 functions calling each other. | <a href="../chapters/ch05-choosing-compute.md#sec-serverless-functions">5.3</a> |
| Containers for untrusted code | A team runs code written by an AI agent in a normal container on a shared cluster. | <a href="../chapters/ch05-choosing-compute.md#sec-microvms-and-webassembly">5.4</a> |
| Every team its own platform | Three teams each choose a different container service. | <a href="../chapters/ch05-choosing-compute.md#sec-compute-decision-method">5.5</a> |
| The hand-tuned cluster | A team adjusts its cluster’s platform services by hand during incidents. | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-cluster-design">6.1</a> |
| Clusters as pets | Twelve clusters are created by different projects over two years. | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-multi-cluster-and-fleets">6.2</a> |
| Namespaces without quotas | A data team runs a large job in the shared production cluster. | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-tenancy">6.3</a> |
| A distribution for its own sake | A team installs a commercial distribution on cloud virtual machines for portability. | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-managed-self-managed-distributions">6.4</a> |
| Kubernetes as a badge | A small team insists on its own cluster to learn Kubernetes. | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-alternatives-to-kubernetes">6.5</a> |
| The single-zone database | A team runs a self-managed database on a zonal volume in a three-zone cluster. | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-volumes-and-persistent-storage">7.1</a> |
| Operators without skills | A team installs a database operator because it was quick to deploy. | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-managed-or-self-run-databases">7.2</a> |
| The bucket that was never private | A marketing team creates a bucket for a campaign and makes it public for testing. | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-file-and-object-storage">7.3</a> |
| Data in one region, services in another | A new service runs in the second region to balance load. | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-data-near-compute">7.4</a> |
| Two primaries after a network split | A failover script promotes the replica while the old primary still runs behind a broken link. | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-state-during-failover">7.5</a> |
| Training-class hardware for inference | A team serves a mid-size model on the largest accelerator instance. | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-accelerators">8.1</a> |
| One region for every AI call | The gateway and its model endpoint run in one region. | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-serving-models">8.2</a> |
| The open egress | An agent that summarizes supplier emails runs with default internet access. | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-agent-runtimes">8.3</a> |
| A sandbox with the keys inside | A team runs agent code in a microVM but mounts a service account key with write access to all stores. | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-agent-sandboxes">8.4</a> |
| The peak without a plan | An assistant runs on on-demand capacity only. | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-cost-and-capacity">8.5</a> |
| Everything at the edge | A team moves a whole store application to the site to be safe. | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-edge-patterns">9.1</a> |
| Fixed addresses everywhere | Store services call printers and terminals by fixed addresses. | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-kubernetes-at-the-edge">9.2</a> |
| Offline limits nobody set | A store loses its network for five hours. | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-disconnected-operation">9.3</a> |
| The model that shipped to every store | A new queue model goes to all stores at once. | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-inference-at-the-edge">9.4</a> |
| Desired state with local edits | A store technician changes a setting on a node to fix a printer. | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-managing-edge-fleets">9.5</a> |



<a id="sec_e_8"></a>

## E.8 Anti-Patterns in Part III — Network Design

<a id="tbl-e-8"></a>



Table E.8: Anti-patterns from Chapters 10–14

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| The subnet sized for today | A team gives its cluster a /24 subnet for nodes and pods. | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-networks-and-subnets">10.1</a> |
| Every account its own firewall | Each team deploys firewall appliances in its account. | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-hub-and-spoke">10.2</a> |
| The private peering | A team peers its spoke directly with a partner’s network to save a hub change. | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-landing-zone-network">10.3</a> |
| Stretched layer 2 | A team stretches a VLAN between the colocation hub and the old data centre to move servers without readdressing. | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-data-centre-fabrics">10.4</a> |
| The default range | A team creates an account with the provider’s default range. | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-address-plans">10.5</a> |
| The peering web | Teams peer accounts directly as needs arise. | <a href="../chapters/ch11-connectivity-patterns.md#sec-peering-and-transit">11.1</a> |
| Private endpoint, public door open | A team adds a private endpoint to its database but leaves public access enabled. | <a href="../chapters/ch11-connectivity-patterns.md#sec-private-endpoints">11.2</a> |
| The forgotten tunnel | A VPN to a former logistics partner stays up for three years. | <a href="../chapters/ch11-connectivity-patterns.md#sec-vpns">11.3</a> |
| Zero trust in name | A team publishes its application through the access service but gives every employee access. | <a href="../chapters/ch11-connectivity-patterns.md#sec-zero-trust-network-access">11.4</a> |
| Two links, one building | A solution’s two interconnects terminate in the same provider location. | <a href="../chapters/ch11-connectivity-patterns.md#sec-dedicated-links">11.5</a> |
| The shallow health check | A checkout service returns “OK” from its health endpoint even when its database connection pool is exhausted. | <a href="../chapters/ch12-load-balancing.md#sec-layer-4-and-layer-7">12.1</a> |
| The failover that waited for caches | A team relies on DNS steering with a five-minute time-to-live. | <a href="../chapters/ch12-load-balancing.md#sec-global-load-balancing">12.2</a> |
| Annotation lock-in | A cluster has 140 ingress rules with controller-specific annotations for timeouts and rewrites. | <a href="../chapters/ch12-load-balancing.md#sec-ingress-and-gateway-api">12.3</a> |
| Retries everywhere | The API gateway, the cluster gateway, the mesh and the client library each try a failed call up to three times in all. | <a href="../chapters/ch12-load-balancing.md#sec-api-gateways">12.4</a> |
| Scaling during the peak | A promotion starts at 08:00 and autoscaling begins adding nodes at 08:02. | <a href="../chapters/ch12-load-balancing.md#sec-traffic-shaping">12.5</a> |
| The resolver in one place | Stores and colocation forward internal queries to resolvers in one cloud region. | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-dns-architecture">13.1</a> |
| The cache that served the wrong country | A page with prices is cached without the country in its key. | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-anycast-global-delivery">13.2</a> |
| The purge before the sale | A team purges the whole CDN an hour before Black Friday to publish new banners. | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-content-delivery-networks">13.3</a> |
| The open origin | A web shop’s old DNS record still points to its origin balancer. | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-waf-and-ddos">13.4</a> |
| Business logic at the edge | A team implements promotion rules in an edge function to make pages faster. | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-compute-at-the-edge">13.5</a> |
| The flat cluster | A vulnerability in a recommendation service lets an attacker run code in its pod. | <a href="../chapters/ch14-service-to-service-networking.md#sec-east-west-traffic">14.1</a> |
| The mesh nobody can debug | A team installs a mesh with every feature enabled. | <a href="../chapters/ch14-service-to-service-networking.md#sec-service-mesh">14.2</a> |
| Policies from the diagram | A team writes network policies from the design diagram. | <a href="../chapters/ch14-service-to-service-networking.md#sec-ebpf-networking">14.3</a> |
| The cached address | A service resolves its database’s name once at start-up and keeps the address. | <a href="../chapters/ch14-service-to-service-networking.md#sec-service-discovery">14.4</a> |
| The forgotten DNS rule | A team applies default deny to a namespace and forgets to allow DNS. | <a href="../chapters/ch14-service-to-service-networking.md#sec-network-policies">14.5</a> |



<a id="sec_e_9"></a>

## E.9 Anti-Patterns in Part IV — Quality Attributes

<a id="tbl-e-9"></a>



Table E.9: Anti-patterns from Chapters 15–19

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| The global configuration push | A team spreads its service across three zones and deploys a broken configuration to all three in one step. | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-failure-domains">15.1</a> |
| Redundant at 80 % | A service runs in three zones, each at 80 % of capacity during the peak. | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-redundancy-patterns">15.2</a> |
| The identity service in one region | A solution spans two regions, but the identity service it relies on runs only in the first. | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-hidden-dependencies">15.3</a> |
| The liveness check that tested the database | Every pod’s liveness check queries the database. | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-health-and-self-healing">15.4</a> |
| The target nobody calculated | A solution promises 99.99 % to the business. | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-calculations">15.5</a> |
| One objective for every disaster | A solution states a one-hour recovery time for all scenarios. | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-recovery-objectives">16.1</a> |
| Pilot light without quotas | A pilot light design needs 120 nodes in the recovery region at failover. | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-recovery-topologies">16.2</a> |
| The backup admin | An attacker compromises a cloud administrator account and deletes every snapshot before starting encryption. | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-immutable-backups">16.3</a> |
| The forgotten queue | After a regional failover, orders are in the recovery region’s database, but 4,000 confirmation messages were in a queue that was not replicated. | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-data-replication">16.4</a> |
| The test that skipped the hard part | A team tests failover by promoting the database replica and calls it done. | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-testing-recovery">16.5</a> |
| The average-day load test | A team load tests at twice the average and declares the solution ready for December. | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-sizing-and-load-models">17.1</a> |
| CPU for a waiting service | A checkout service scales on CPU, but it spends most of its time waiting on the database. | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-autoscaling">17.2</a> |
| The port exhaustion | A service calls a provider through one NAT address, opening a new connection per call. | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-network-latency-throughput">17.3</a> |
| Dashboards full of green | Every infrastructure dashboard is green while customers in one country cannot check out. | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-what-to-measure">17.4</a> |
| Observability in the failed region | A team’s dashboards and alerts run in the primary region only. | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-where-telemetry-goes">17.5</a> |
| The test environment that never sleeps | A solution keeps four non-production environments at production size, running all year. | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-drivers">18.1</a> |
| The total cost headline | A monthly report leads with total cloud cost, which rises every month with growth. | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-unit-costs">18.2</a> |
| Storage through the NAT gateway | A data pipeline reads terabytes from object storage in its own region through a NAT gateway. | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-transfer-and-network-charges">18.3</a> |
| Commit, then shrink | A team buys three-year reserved capacity for its launch sizes. | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-rightsizing-and-commitments">18.4</a> |
| The anomaly found at month end | A test of a new data job runs in a loop over a weekend and costs EUR 18,000. | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-fitness-function">18.5</a> |
| The key in the image | A team bakes a cloud access key into a container image for convenience. | <a href="../chapters/ch19-identity-access-and-security.md#sec-identities">19.1</a> |
| The pipeline with owner rights | A deployment pipeline runs with owner rights on the production account for convenience. | <a href="../chapters/ch19-identity-access-and-security.md#sec-least-privilege">19.2</a> |
| The debugging address | An engineer gives a database a public address for an hour to debug from home. | <a href="../chapters/ch19-identity-access-and-security.md#sec-private-by-default">19.3</a> |
| The key that stayed behind | A database is replicated to the recovery region, but its customer-managed key exists only in the primary region. | <a href="../chapters/ch19-identity-access-and-security.md#sec-encryption-and-keys">19.4</a> |
| The agent in the admin group | A team adds its agent to the platform engineers’ group to save time. | <a href="../chapters/ch19-identity-access-and-security.md#sec-agent-permissions">19.5</a> |



<a id="sec_e_10"></a>

## E.10 Anti-Patterns in Part V — Delivery and Transition

<a id="tbl-e-10"></a>



Table E.10: Anti-patterns from Chapters 20–23

| Anti-pattern | What goes wrong, and the remedy | Section |
|:---|:---|:---|
| Rehost and forget | An application is rehosted for speed with a plan to replatform within a year. | <a href="../chapters/ch20-migrating-workloads.md#sec-migration-patterns">20.1</a> |
| The rollback nobody tested | A cutover fails at 02:00, and the team starts the rollback written in the plan. | <a href="../chapters/ch20-migrating-workloads.md#sec-cutover-and-rollback">20.2</a> |
| The schema change during replication | A team adds a column to the source while continuous replication runs. | <a href="../chapters/ch20-migrating-workloads.md#sec-migrating-data">20.3</a> |
| The old database still writable | After a cutover, the old database stays writable for safety. | <a href="../chapters/ch20-migrating-workloads.md#sec-migrating-networks">20.4</a> |
| The date that could not move | A cutover goes ahead because the date was announced, with two criteria unmet. | <a href="../chapters/ch20-migrating-workloads.md#sec-migration-readiness">20.5</a> |
| Split across providers for its own sake | A team runs its front end on one provider and its database on another to “avoid lock-in”. | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-reasons-for-multi-cloud">21.1</a> |
| The portable platform nobody uses | A team builds an abstraction over three providers’ queues. | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-abstraction-layers">21.2</a> |
| Portable on paper | A team claims its service is portable because it runs on Kubernetes. | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-kubernetes-portability">21.3</a> |
| The raw copy | A team copies all order events to a second provider every night for one weekly report. | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-data-gravity-portability">21.4</a> |
| Portability for everything | A strategy requires every solution to be portable. | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-cost-of-portability">21.5</a> |
| The diagram for everyone | A team draws one large diagram with every component, address and flow. | <a href="../chapters/ch22-documenting-infrastructure.md#sec-views-and-diagrams">22.1</a> |
| The generated wall chart | A team generates a diagram of every resource in 40 accounts. | <a href="../chapters/ch22-documenting-infrastructure.md#sec-generated-diagrams">22.2</a> |
| The decision in a chat | A team decides to use one zone for a batch component in a chat thread. | <a href="../chapters/ch22-documenting-infrastructure.md#sec-decision-records">22.3</a> |
| The runbook with screenshots | A runbook guides operators through console screens with screenshots. | <a href="../chapters/ch22-documenting-infrastructure.md#sec-runbooks">22.4</a> |
| The document graveyard | A wiki holds 300 infrastructure pages, most last edited years ago. | <a href="../chapters/ch22-documenting-infrastructure.md#sec-keeping-documents-true">22.5</a> |
| The rewrite that never shipped | A team stops improving its solution to build a new version from scratch. | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-modernizing-in-place">23.1</a> |
| The dangling record | A retired service’s DNS record still points to a cloud address that was released. | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-retiring-infrastructure">23.2</a> |
| Sustainability as a report only | An enterprise publishes a yearly emissions figure, but no solution has a target or a measure. | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-sustainability-in-design">23.3</a> |
| The preview in production | A team builds a production feature on a service in preview. | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-adopting-new-services">23.4</a> |
| Reviews as audits | Teams prepare for reviews as for an exam, hiding problems and arguing findings. | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-reviews-over-time">23.5</a> |

---

← [Appendix D — Solution Infrastructure Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
