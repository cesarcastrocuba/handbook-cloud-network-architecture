← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalog lists the recurring decisions from the Decision & Trade-off callouts of each chapter, with the options that the chapter compares. It is a starting point for a decision record. Find the decision, then read the options and their consequences in the cited section. Record the choice with its reasons, the source of its numbers and the event that would reopen it.

**Using the catalog.** Go through one part of the book per design review. Mark the decisions that the solution has already taken by default, because a template or a console chose for it. These are the interesting ones.

**Which decisions are hard to reverse.** Most choices here can be changed within weeks. A few cannot. They concern the address ranges of networks and clusters, the database engine and its replication, and the recovery topology. They also concern the entry points that partners and customers depend on. Spend the time on these.

**Which decisions expire.** Choices of services and products are valid for a year or two. Decisions on topology, tiers, identity models and data placement are valid for several years. Write the expiry into the record.

<a id="sec_f_1"></a>

## F.1 Chapter 1: Cloud and Network Architecture Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide who owns the infrastructure design of a solution. | A named cloud and network architect; The solution architect; The platform team | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-what-this-architect-decides">1.1</a> |
| Decide how many infrastructure views a solution design needs. | Placement, network and traffic only; All six views; Views on request | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-views-of-infrastructure">1.2</a> |
| Decide how a solution should handle a landing zone feature it needs but lacks. | Request the feature from the platform team; Time-boxed exception with own build; Adapt the design to the zone | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-building-on-the-landing-zone">1.3</a> |
| Decide where infrastructure decision records live. | With the infrastructure code; In a shared architecture repository; Both, with links | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-decisions-and-records">1.4</a> |
| Decide how much prototyping a solution design should include. | None beyond reference designs; Targeted spikes on the top risks; Full pilot of the design | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-working-method">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: Infrastructure Requirements

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to set the availability target of a new service. | From the business impact of downtime; From the service level promised to customers; From the platform’s standard tiers | <a href="../chapters/ch02-infrastructure-requirements.md#sec-quality-attributes">2.1</a> |
| Decide how much headroom to keep in a solution’s capacity. | Enough to lose one zone at peak; A fixed margin above peak; Elastic scaling with quota headroom only | <a href="../chapters/ch02-infrastructure-requirements.md#sec-capacity-and-growth">2.2</a> |
| Decide at which percentile to state latency targets. | 95th percentile; 99th percentile; Average with a maximum | <a href="../chapters/ch02-infrastructure-requirements.md#sec-latency-budgets">2.3</a> |
| Decide how to meet a strict data residency requirement. | Provider regions in the allowed area; Sovereign or national offering; Customer-held keys with standard regions | <a href="../chapters/ch02-infrastructure-requirements.md#sec-compliance-and-residency">2.4</a> |
| Decide how often to run failover tests for an important service. | Before go-live and yearly; Quarterly; Continuously, with automated fault injection | <a href="../chapters/ch02-infrastructure-requirements.md#sec-requirements-into-tests">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Cloud Service Models and Building Blocks

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the default service model for new components. | Managed services first; Containers on a managed platform; IaaS | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-service-models">3.1</a> |
| Decide how many zones a production service should use. | Three zones; Two zones; One zone with fast rebuild | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-regions-zones-edge">3.2</a> |
| Decide who owns customer-side tasks for shared managed services. | The platform team for all consumers; Each solution team; Split by task in a matrix | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-shared-responsibility">3.3</a> |
| Decide how to handle a fixed limit that the expected load will exceed. | Partition across instances or accounts; Choose another service; Reduce usage by design | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-limits-and-quotas">3.4</a> |
| Decide the level of abstraction for a stateful component. | Managed service; Self-run on Kubernetes; Self-run on virtual machines | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-choosing-abstraction">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Reference Architectures and Well-Architected Reviews

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how many enterprise reference designs to maintain. | Four to six covering common solution types; One per platform; Many, one per technology | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-architectures">4.1</a> |
| Decide which framework to use for solution reviews. | The hosting provider’s framework plus enterprise questions; A neutral question set built by the enterprise; The provider’s framework only | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-well-architected-frameworks">4.2</a> |
| Decide who facilitates well-architected reviews. | A central architecture team; Peer architects from other solutions; The provider’s or a partner’s architects | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-running-a-review">4.3</a> |
| Decide when a fitness function should block changes. | Only for critical security and resilience rules; For every rule with high confidence; Never; report only | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-fitness-functions">4.4</a> |
| Decide how to handle high-risk findings that compete with feature work. | Fix before new features; Reserved capacity share each period; Formal risk acceptance with expiry | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-findings-to-improvements">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Choosing Compute

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide when a component should run on virtual machines. | When software needs a full operating system or server licences; As a transition step before containers; Never for new components | <a href="../chapters/ch05-choosing-compute.md#sec-virtual-machines-and-bare-metal">5.1</a> |
| Decide where a new containerized service should run. | Serverless containers; Managed container service; Shared managed Kubernetes platform | <a href="../chapters/ch05-choosing-compute.md#sec-containers-and-managed-services">5.2</a> |
| Decide whether a task should run as a function. | Function; Serverless container; Long-running service | <a href="../chapters/ch05-choosing-compute.md#sec-serverless-functions">5.3</a> |
| Decide how to isolate code that the enterprise did not write or review. | Sandboxed container runtime; MicroVM per task; Managed sandbox service | <a href="../chapters/ch05-choosing-compute.md#sec-microvms-and-webassembly">5.4</a> |
| Decide the default compute option for new services. | Containers on the shared Kubernetes platform; Serverless containers; Choose per service with the method | <a href="../chapters/ch05-choosing-compute.md#sec-compute-decision-method">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Kubernetes Platform Architecture

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how the control plane of cloud clusters should be run. | Provider-managed control plane; Self-run control plane; Provider-managed control plane and nodes | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-cluster-design">6.1</a> |
| Decide how often to upgrade production clusters. | Every minor release, staged; Every second minor release; Only when support ends | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-multi-cluster-and-fleets">6.2</a> |
| Decide how to separate workloads that handle sensitive data. | Dedicated node pool in a shared cluster; Dedicated cluster; Virtual cluster on shared nodes | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-tenancy">6.3</a> |
| Decide the Kubernetes option for cloud clusters. | Provider-managed service; Distribution on cloud machines; Provider service for most, distribution where needed | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-managed-self-managed-distributions">6.4</a> |
| Decide whether a small team should use Kubernetes. | Shared platform run by a platform team; Serverless or managed containers; Own cluster | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-alternatives-to-kubernetes">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Storage and Stateful Workloads

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where a self-run stateful component keeps its data on Kubernetes. | Provider zonal volumes with application replication; Regional replicated volumes; Storage product on the cluster | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-volumes-and-persistent-storage">7.1</a> |
| Decide how to run a standard relational database for a new solution. | Managed service; Operator on the shared Kubernetes platform; Self-run on virtual machines | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-managed-or-self-run-databases">7.2</a> |
| Decide how to store large media files for a web shop. | Object storage behind a content delivery network; Managed file share; Database blobs | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-file-and-object-storage">7.3</a> |
| Decide how to serve readers far from the primary database. | Read replica near the readers; Cache near the readers; Readers call the primary | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-data-near-compute">7.4</a> |
| Decide how failover of a regional database is triggered. | Manual decision with automated steps; Fully automatic; Automatic with a human confirmation step | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-state-during-failover">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Infrastructure for AI: Accelerators and Agent Sandboxes

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how to secure accelerator capacity for a seasonal peak. | Reservation or capacity block for the peak weeks; On-demand with a fallback route to another region or model; Commitment over one to three years | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-accelerators">8.1</a> |
| Decide whether to self-serve a model. | Managed model service; Self-served open-weight model; Both behind a gateway | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-serving-models">8.2</a> |
| Decide where the enterprise’s agents run. | Managed agent runtime of the primary provider; The enterprise’s AI platform; Both, by risk and need | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-agent-runtimes">8.3</a> |
| Decide the isolation level for an agent that runs generated code. | Sandboxed container runtime on the platform; MicroVM per session, on the platform or managed; Separate account and network | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-agent-sandboxes">8.4</a> |
| Decide how to cover the base load of an interactive AI service. | Provisioned throughput or reservation; On-demand only; Self-served on reserved accelerators | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-cost-and-capacity">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Hybrid and Edge Solutions

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how a site function should behave during network loss. | Run locally and synchronize later; Read from a local cache; Pause and queue requests | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-edge-patterns">9.1</a> |
| Decide how many edge nodes a site needs. | One node, with fast replacement; Two nodes; Three or more nodes | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-kubernetes-at-the-edge">9.2</a> |
| Decide how long a site function should work offline. | Longer than the longest expected outage; As long as business limits allow; Short, then pause | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-disconnected-operation">9.3</a> |
| Decide where a vision model for sites should run. | At the site, on edge accelerators; Centrally, with video streamed; Centrally on sampled frames | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-inference-at-the-edge">9.4</a> |
| Decide how quickly fleet changes reach all sites. | Rings over days with health checks; Rings over hours; All sites at once | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-managing-edge-fleets">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Virtual and Data Centre Network Design

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how Kubernetes pods get addresses in a cloud network. | Routable addresses from the virtual network; Non-routed secondary or overlay ranges; IPv6 for pods | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-networks-and-subnets">10.1</a> |
| Decide where traffic between spokes is inspected. | Central firewall in the hub; Security rules at the spokes only; Both, by zone | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-hub-and-spoke">10.2</a> |
| Decide how a solution gets a public entry point. | Through the enterprise’s delivery and protection service; Public load balancer in an approved subnet; No public entry; access through private links | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-landing-zone-network">10.3</a> |
| Decide the network design for a small colocation footprint. | Small spine-leaf with EVPN and VXLAN; Collapsed pair of switches; Provider-managed colocation network | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-data-centre-fabrics">10.4</a> |
| Decide how to provide addresses for many Kubernetes pods. | Non-routed ranges reused per cluster; IPv6 for pods; Large routable ranges per cluster | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-address-plans">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: Connectivity Patterns

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how two high-traffic networks in the same region should connect. | Through the transit hub; Direct peering, recorded and reviewed; Merge into one network | <a href="../chapters/ch11-connectivity-patterns.md#sec-peering-and-transit">11.1</a> |
| Decide where to place private endpoints for a widely used managed service. | Shared endpoint in the hub; Dedicated endpoint per solution; Both, by sensitivity | <a href="../chapters/ch11-connectivity-patterns.md#sec-private-endpoints">11.2</a> |
| Decide how a partner should reach a solution. | APIs through the gateway; Private service exposure; Site-to-site VPN | <a href="../chapters/ch11-connectivity-patterns.md#sec-vpns">11.3</a> |
| Decide how remote administrators reach production systems. | Privileged access management with just-in-time elevation; Zero trust access to a bastion service; User VPN with strong authentication | <a href="../chapters/ch11-connectivity-patterns.md#sec-zero-trust-network-access">11.4</a> |
| Decide how a solution’s critical traffic between cloud and colocation is protected against link failure. | Two diverse dedicated links; Dedicated link plus VPN backup; Single dedicated link | <a href="../chapters/ch11-connectivity-patterns.md#sec-dedicated-links">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Load Balancing and Traffic Management

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where TLS ends for a web service. | At the layer 7 balancer, re-encrypted to backends; At the layer 7 balancer, plain to backends in a private network; At the backend, layer 4 passthrough | <a href="../chapters/ch12-load-balancing.md#sec-layer-4-and-layer-7">12.1</a> |
| Decide how users reach a solution running in two regions. | Anycast global balancer; DNS steering with health checks; Single region with manual DNS failover | <a href="../chapters/ch12-load-balancing.md#sec-global-load-balancing">12.2</a> |
| Decide how a cluster receives external HTTP traffic. | Gateway API implementation behind a cloud balancer; Ingress controller; Cloud balancer directly to services | <a href="../chapters/ch12-load-balancing.md#sec-ingress-and-gateway-api">12.3</a> |
| Decide which component handles authentication of external API consumers. | API gateway; Cluster gateway with identity policies; Each service | <a href="../chapters/ch12-load-balancing.md#sec-api-gateways">12.4</a> |
| Decide how a service protects itself from more traffic than it can serve. | Rate limits per consumer and load shedding by priority; Queue requests that can wait; Scale without limits | <a href="../chapters/ch12-load-balancing.md#sec-traffic-shaping">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: DNS, CDN and Edge Delivery

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where internal name resolution for a hybrid estate is anchored. | Central resolvers in each cloud hub with forwarding to colocation; Resolvers in colocation, forwarding to the cloud; Both, with conditional forwarding per zone | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-dns-architecture">13.1</a> |
| Decide how a multi-country web shop is addressed. | One domain with country paths; Country domains; Subdomains per country | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-anycast-global-delivery">13.2</a> |
| Decide how long catalogue pages are cached at the edge. | Minutes, with purge on price changes; Seconds, with stale-while-revalidate; Not cached | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-content-delivery-networks">13.3</a> |
| Decide where the web application firewall runs. | At the edge provider; At the regional balancer; Both | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-waf-and-ddos">13.4</a> |
| Decide where image resizing happens. | At the edge, cached; At upload, fixed sizes in storage; In a regional service | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-compute-at-the-edge">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Service-to-Service Networking

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how traffic between services is encrypted. | Platform-provided mutual TLS (mesh or network layer); TLS in each application; Network encryption between nodes only | <a href="../chapters/ch14-service-to-service-networking.md#sec-east-west-traffic">14.1</a> |
| Decide whether a solution adopts a service mesh. | Adopt, sidecarless, encryption and identity first; Adopt, sidecar model with full features; Do not adopt; network policies and application TLS | <a href="../chapters/ch14-service-to-service-networking.md#sec-service-mesh">14.2</a> |
| Decide what provides encryption and identity between services in a cluster. | eBPF plugin with mesh features; Full service mesh; Application TLS | <a href="../chapters/ch14-service-to-service-networking.md#sec-ebpf-networking">14.3</a> |
| Decide how two clusters’ services call each other. | Through gateways with exported services; Mesh federation with shared identity; Events through an integration platform | <a href="../chapters/ch14-service-to-service-networking.md#sec-service-discovery">14.4</a> |
| Decide how strictly egress from clusters is controlled. | Allow lists per namespace by DNS name; Central egress gateway with logging; Open egress with monitoring | <a href="../chapters/ch14-service-to-service-networking.md#sec-network-policies">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Availability and Multi-Zone Design

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide which failure domains a tier 2 solution must survive. | Zone failure with short impact; Zone failure without impact; Instance failure only, recovery from backup | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-failure-domains">15.1</a> |
| Decide how much spare capacity a tier 1 service keeps for the loss of a zone. | Enough for full peak load in surviving zones; Enough for normal load; degraded mode at peak; Rely on autoscaling | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-redundancy-patterns">15.2</a> |
| Decide how a solution handles a shared platform service being unavailable. | Keep running with cached data and no changes; Fail over to a second instance of the shared service; Accept the outage | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-hidden-dependencies">15.3</a> |
| Decide where zone failure tests run. | Staging regularly, production in planned windows; Staging only; Not tested | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-health-and-self-healing">15.4</a> |
| Decide how a path that misses its availability target is fixed. | Add redundancy or fallbacks for the weakest dependencies; Lower the target with the business; Accept the gap and monitor | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-calculations">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Disaster Recovery and Multi-Region Architecture

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the recovery objective for a tier 1 solution in a regional failure. | Hours, with warm standby; Minutes, with active-active; A day, from backups | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-recovery-objectives">16.1</a> |
| Decide the topology for a tier 1 checkout service. | Warm standby; Active-active; Pilot light | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-recovery-topologies">16.2</a> |
| Decide where immutable copies of a tier 1 solution are kept. | Separate organization with compliance-mode locks; Separate account in the same organization; Same account with locks | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-immutable-backups">16.3</a> |
| Decide how a tier 1 database replicates to its recovery region. | Asynchronous with lag monitoring; Synchronous across regions; Backups only | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-data-replication">16.4</a> |
| Decide how often a tier 1 solution tests regional failover. | Twice a year, including failback; Yearly; Only on major changes | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-testing-recovery">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Performance, Capacity and Observability

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how capacity for a known yearly peak is planned. | Load model from last year, growth and promotions, tested at peak plus headroom; Last year’s peak plus a margin; Autoscaling without planning | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-sizing-and-load-models">17.1</a> |
| Decide how a web service scales during a promotion. | Scale in advance, autoscale above the raised minimum; Autoscale on requests with high headroom; Fixed capacity at expected peak | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-autoscaling">17.2</a> |
| Decide how a solution’s high-volume calls to an external provider leave the network. | Pooled connections through NAT with enough addresses; Private connectivity to the provider; Direct public addresses per instance | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-network-latency-throughput">17.3</a> |
| Decide what alerts wake an on-call engineer. | Breaches of user-facing targets and imminent limits; Every resource threshold; Only outages reported by users | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-what-to-measure">17.4</a> |
| Decide where a multi-region solution’s telemetry is stored. | In each region, with central views; In one region; In an external platform | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-where-telemetry-goes">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Cost-Aware Infrastructure Design

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how non-production environments are run. | Smaller, stopped outside working hours; Created per test, removed after; Production-sized, always on | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-drivers">18.1</a> |
| Decide how shared cluster costs are allocated to solutions. | By namespace resource requests; By share of nodes or traffic, estimated; Not allocated, platform budget | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-unit-costs">18.2</a> |
| Decide how services prefer zones for internal calls. | Topology-aware routing with balanced instances per zone; Even spreading across zones; Single zone for chatty components | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-transfer-and-network-charges">18.3</a> |
| Decide how much of a solution’s baseline is covered by commitments. | 70 % to 80 % of the stable baseline; Close to 100 %; None | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-rightsizing-and-commitments">18.4</a> |
| Decide what happens when a change raises a solution’s cost above a threshold. | Approval by the solution architect; Warning only; Block until budget is raised | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-fitness-function">18.5</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Identity, Access and Security by Design

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how a cluster workload accesses a managed database. | Workload identity with database identity integration; Secret from a secrets manager, rotated automatically; Password in configuration | <a href="../chapters/ch19-identity-access-and-security.md#sec-identities">19.1</a> |
| Decide how engineers get production write access. | Through the pipeline only; elevation for incidents; Standing operator roles with logging; Shared administrator account | <a href="../chapters/ch19-identity-access-and-security.md#sec-least-privilege">19.2</a> |
| Decide how an administrative interface is reached. | Zero trust access with elevation; Bastion service in a private network; Public address with allow list | <a href="../chapters/ch19-identity-access-and-security.md#sec-private-by-default">19.3</a> |
| Decide who holds the master keys for tier 1 data. | Customer-managed keys in the provider’s key service; External keys outside the provider; Provider-managed keys | <a href="../chapters/ch19-identity-access-and-security.md#sec-encryption-and-keys">19.4</a> |
| Decide how a remediation agent changes production. | Designed actions with approval above a threshold; Designed actions, all automatic; General permissions with logging | <a href="../chapters/ch19-identity-access-and-security.md#sec-agent-permissions">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: Migrating Workloads

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide the migration pattern for a database behind a rehosted application. | Replatform to a managed engine; Rehost on virtual machines; Refactor into the data platform | <a href="../chapters/ch20-migrating-workloads.md#sec-migration-patterns">20.1</a> |
| Decide when a cutover is rolled back. | Predefined criteria, decided before the point of no return; Judgement of the cutover lead; No rollback, fix forward | <a href="../chapters/ch20-migrating-workloads.md#sec-cutover-and-rollback">20.2</a> |
| Decide how a 1 TB tier 1 database is migrated. | Continuous replication with a short switch; Copy and switch over a long window; Dual writes from the application | <a href="../chapters/ch20-migrating-workloads.md#sec-migrating-data">20.3</a> |
| Decide what happens to the old system after cutover. | Read-only for a set period, then stopped; Kept writable with reverse replication; Switched off at once | <a href="../chapters/ch20-migrating-workloads.md#sec-migrating-networks">20.4</a> |
| Decide who makes the go or no-go decision for a tier 1 cutover. | Migration lead with business and operations owners; Migration lead alone; Programme board | <a href="../chapters/ch20-migrating-workloads.md#sec-migration-readiness">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Multi-Cloud and Portable Solutions

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide where a solution runs when the enterprise has a primary and a second provider. | Primary provider with a tested exit plan; Second provider; Both, active | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-reasons-for-multi-cloud">21.1</a> |
| Decide how a tier 1 solution’s database is made portable. | Open-source engine as a managed service; Provider’s proprietary engine with export tested; Self-run engine on Kubernetes | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-abstraction-layers">21.2</a> |
| Decide how much of a solution’s Kubernetes configuration is provider-neutral. | Workloads neutral, integrations in provider modules; Provider-specific throughout; Neutral including self-run storage and balancers | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-kubernetes-portability">21.3</a> |
| Decide how a workload in a second provider gets its data. | Aggregated or incremental data, transferred on schedule; Full copy kept in sync; Remote queries across providers | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-data-gravity-portability">21.4</a> |
| Decide which solutions are made portable. | Solutions in important business services’ critical paths; All solutions; None, contracts only | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-cost-of-portability">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Documenting Infrastructure Architecture

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide which notation the enterprise uses for infrastructure views. | A standard model with deployment diagrams and a shared legend; Provider icon sets; Free-form per team | <a href="../chapters/ch22-documenting-infrastructure.md#sec-views-and-diagrams">22.1</a> |
| Decide the source for the network view of a solution. | Generated from accounts and inventories, with intent compared; Generated from infrastructure code; Hand-drawn, reviewed quarterly | <a href="../chapters/ch22-documenting-infrastructure.md#sec-generated-diagrams">22.2</a> |
| Decide where infrastructure decision records are kept. | In the solution’s repository, next to the code; In a central architecture repository; In a wiki | <a href="../chapters/ch22-documenting-infrastructure.md#sec-decision-records">22.3</a> |
| Decide how runbooks are maintained. | Owned per team, tested in drills, updated after use; Reviewed yearly on paper; Written once | <a href="../chapters/ch22-documenting-infrastructure.md#sec-runbooks">22.4</a> |
| Decide what happens when a design document passes its review date. | Warning in the pipeline and owner notified; Block changes until reviewed; Nothing | <a href="../chapters/ch22-documenting-infrastructure.md#sec-keeping-documents-true">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Evolving Cloud Solutions

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Decide how a solution keeps its cluster versions current. | Scheduled upgrades every release cycle, tested in staging; Upgrades when support ends; Provider automatic upgrades | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-modernizing-in-place">23.1</a> |
| Decide how long a retired system’s backups are kept after removal. | According to data retention rules, then deleted; Indefinitely, just in case; Deleted at removal | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-retiring-infrastructure">23.2</a> |
| Decide how a flexible batch workload chooses where to run. | The permitted region with lowest carbon intensity; The region of its data; Cheapest region | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-sustainability-in-design">23.3</a> |
| Decide when a new provider service may be used in production. | After a trial with criteria met and a module published; When generally available, at the team’s discretion; At once, including previews | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-adopting-new-services">23.4</a> |
| Decide how often tier 1 solutions are reviewed. | Yearly, plus triggered reviews; Every two years, plus triggered reviews; Only when triggered | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-reviews-over-time">23.5</a> |

---

← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →
