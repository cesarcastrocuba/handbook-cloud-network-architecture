← [11. Connectivity Patterns](ch11-connectivity-patterns.md) · [Contents](../../README.md) · [13. DNS, CDN and Edge Delivery](ch13-dns-cdn-and-edge.md) →

<a id="sec-traffic-management"></a>

# 12. Load Balancing and Traffic Management

Every request to a solution passes through components that decide where it goes. Load balancers spread requests over instances and zones. Global balancers choose regions. Ingress and gateways route requests inside clusters and expose APIs. Rate limits protect services from more traffic than they can serve. This chapter describes these components as one traffic path and shows how to design it for failure. It closes with shifting the retailer’s checkout traffic between regions.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution moves from one zone to several, or from one region to two.
> - Kubernetes clusters need a standard way to receive traffic.
> - An API gateway, an ingress controller and a load balancer all sit in one path, and nobody knows which does what.
> - A traffic spike or a misbehaving client overwhelms a service.
> - Failover between regions depends on a manual DNS change.

> [!TIP]
>
> ### Key Takeaway
>
> The traffic path is designed as a chain: global entry, regional balancer, ingress or gateway, service. Each layer has one clear job, a health check that reflects real readiness and a known behaviour when its backends fail. Traffic is shifted in steps that the receiving side can absorb. Rate limits protect each layer from the one in front of it.

<a id="sec-layer-4-and-layer-7"></a>

## 12.1 Layer 4 and Layer 7 Load Balancing

Load balancers work at different layers of the network stack. This section describes what each layer can see and decide. <a href="#fig-12-1">Figure 12.1</a> contrasts balancing connections at layer 4 with balancing requests at layer 7.



<a id="fig-12-1"></a>

![Layer 4 and layer 7 load balancing: connections versus requests](../../assets/diagrams/rendered/ch12-layers.png)

*Figure 12.1: Layer 4 and layer 7 load balancing: connections versus requests*



<a id="sec_12_1_1"></a>

### 12.1.1 Load Balancers

**Definition.** A <span data-term="load-balancer">load balancer</span> is a component that receives traffic on one address and distributes it across several backend instances.

**Purpose.** It spreads load and removes failed instances from service.

**What it includes.** A front-end address and port. A pool of backends. A distribution method, such as round robin or least connections. Health checks that remove failed backends. Connection draining, which lets in-flight requests finish before a backend leaves the pool. Slow start for new backends. Session affinity only where state cannot move. Managed services per region or zone, or software on virtual machines.

**Why it is needed.** Without a load balancer, clients must know every instance and handle failures themselves. With one, instances can be added, replaced and removed without clients noticing.

<a id="sec_12_1_2"></a>

### 12.1.2 Layer 4 Load Balancing

**Definition.** Layer 4 load balancing distributes connections based on addresses and ports, without reading the content of the traffic.

**Purpose.** It gives fast, protocol-neutral distribution.

**What it includes.** Distribution per connection or flow. Support for any TCP or UDP protocol. Passthrough of encrypted traffic without terminating TLS. Very high throughput and low added latency. Source address preservation, depending on the service.

**Why it is needed.** Layer 4 suits databases, message brokers, custom protocols and cases where TLS must end at the backend. It cannot route by path or header. Long-lived HTTP/2 and gRPC connections defeat per-connection balancing. Balance them per request at layer 7.

<a id="sec_12_1_3"></a>

### 12.1.3 Layer 7 Load Balancing

**Definition.** Layer 7 load balancing distributes requests based on their content, such as host names, paths and headers.

**Purpose.** It allows routing, TLS termination and request-level controls in one place.

**What it includes.** TLS termination with managed certificates. Routing by host and path to different pools. Header manipulation. Connection reuse to backends. Integration with web application firewalls (<a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a>). Request logs. HTTP semantics follow <span data-source="rfc-9110">RFC 9110</span>. Some layer 7 and edge services accept HTTP/3 over QUIC, which runs on UDP; check support at every layer of the path.

**Why it is needed.** Most web and API traffic uses layer 7 balancing. It sees requests, so it can make smarter decisions and produce better logs, at the cost of terminating TLS.

<a id="sec_12_1_4"></a>

### 12.1.4 Health Checks

**Definition.** Health checks are periodic probes that a load balancer sends to backends to decide whether they can receive traffic.

**Purpose.** They keep traffic away from instances that cannot serve it.

**What it includes.** A probe protocol, path and interval. Thresholds for marking a backend unhealthy and healthy again. Readiness checks that test what the instance needs to serve. Separate liveness checks that only show the process is running. Timeouts shorter than the interval.

**Why it is needed.** A health check that returns success while the instance cannot reach its database sends traffic to a broken backend. A check that tests every dependency can remove all backends at once when one shared dependency stutters. Readiness should test what the instance itself needs, not the whole system.

<a id="sec_12_1_5"></a>

### 12.1.5 Zonal and Regional Balancing

**Definition.** Zonal and regional balancing describes whether a balancer spreads traffic within one zone or across all zones of a region.

**Purpose.** It keeps a solution available when one zone fails.

**What it includes.** Regional balancers with backends in every zone. Cross-zone distribution, enabled or disabled. Zone affinity to reduce cross-zone charges. Behaviour when a zone loses many backends. Capacity in the surviving zones (<a href="ch15-availability-and-multi-zone.md#sec-availability-design">Chapter 15</a>).

**Why it is needed.** A regional balancer does not make a solution zone-resilient on its own. The backends in the other zones must be able to carry the extra load when one zone fails.

**Example.** The retailer’s order platform used a managed layer 7 balancer in each region with backends in three zones. Its database proxies used a layer 4 balancer, because TLS ended at the database.

> [!WARNING]
>
> ### Common Pitfall
>
> The shallow health check. A checkout service returns “OK” from its health endpoint even when its database connection pool is exhausted. The balancer keeps sending traffic to failing instances for 20 minutes. Make readiness checks test the instance’s own dependencies.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where TLS ends for a web service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At the layer 7 balancer, re-encrypted to backends | Most web services | Routing and inspection; certificates in two places |
> | At the layer 7 balancer, plain to backends in a private network | Low-sensitivity internal traffic | Simplest; traffic unencrypted inside the network |
> | At the backend, layer 4 passthrough | Regulated traffic or mutual TLS with clients | End-to-end encryption; no request routing at the balancer |

<a id="sec-global-load-balancing"></a>

## 12.2 Global Load Balancing and Failover

Solutions in several regions need a way to choose a region for each user. This section describes the options and their failure behaviour. <a href="#fig-12-2">Figure 12.2</a> shows one entry point choosing a region by health, location and weight.



<a id="fig-12-2"></a>

![Global load balancing: one entry point that chooses a region by health, location and weight](../../assets/diagrams/rendered/ch12-global.png)

*Figure 12.2: Global load balancing: one entry point that chooses a region by health, location and weight*



<a id="sec_12_2_1"></a>

### 12.2.1 Global Load Balancing

**Definition.** Global load balancing is the selection of a region or site for each request or user, based on health, location, latency or weight.

**Purpose.** It sends users to a healthy region and allows traffic to move between regions.

**What it includes.** DNS-based steering that returns different addresses per region. Anycast balancers that receive traffic on one global address at many edge locations. Policies by latency, geography, weight or priority. Health checks on each region’s entry point.

**Why it is needed.** Global balancing is what turns two regions into one service. Without it, failover depends on someone changing DNS records during an incident.

<a id="sec_12_2_2"></a>

### 12.2.2 DNS-Based Steering

**Definition.** DNS-based steering answers name queries with the address of the chosen region.

**Purpose.** It gives global distribution with simple, widely supported technology.

**What it includes.** Health-checked records per region. Policies by priority, weight, latency or geography. Time-to-live values that control how long clients cache answers. Works for any protocol.

**Why it is needed.** DNS answers are cached by resolvers and clients, sometimes longer than the time-to-live. A failover by DNS takes minutes for most users and longer for some.

<a id="sec_12_2_3"></a>

### 12.2.3 Anycast Global Balancers

**Definition.** An anycast global balancer advertises one address from many edge locations and forwards traffic to the chosen region over the provider’s network.

**Purpose.** It gives fast failover without waiting for DNS caches.

**What it includes.** One global address. Edge locations that terminate connections near users. Health-based forwarding to regional backends. Layer 7 anycast services terminate TLS at the edge; network-layer accelerators pass TLS through to regional balancers. Integration with CDN and web protection (<a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a>).

**Why it is needed.** Anycast balancers shift traffic in seconds because clients keep the same address. They are provider-specific, and a solution in two providers needs DNS steering above them.

<a id="sec_12_2_4"></a>

### 12.2.4 Active-Active and Active-Passive Traffic

**Definition.** Active-active traffic sends users to all regions at once; active-passive traffic sends users to one region and keeps the other ready.

**Purpose.** It sets how much of the solution runs in each region during normal operation.

**What it includes.** Active-active: users split by location or weight, data replicated in both directions or partitioned by user. Active-passive: one region serves, the other receives replicated data and smaller capacity. Rules for when and how traffic moves.

**Why it is needed.** Active-active needs data designs that accept writes in two regions (Chapter 16). Most enterprise solutions start active-passive and keep active-active for read-heavy or partitioned services.

<a id="sec_12_2_5"></a>

### 12.2.5 Automatic and Controlled Failover

**Definition.** Automatic and controlled failover describes whether traffic moves between regions when health checks fail, or when an operator decides.

**Purpose.** It balances speed against the risk of moving traffic to a region that is not ready.

**What it includes.** Automatic failover for stateless and read-only paths. Operator-triggered failover for paths that write data, after the database is promoted. Runbooks with a single command per step. A decision time agreed in advance (<a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>).

**Why it is needed.** Automatic failover of writing traffic before the database is ready sends writes to a read-only replica. Controlled failover is slower but predictable.

**Example.** After the month 14 failover test, the retailer put a global anycast balancer in front of the order platform’s two regional balancers. Static pages and catalogue reads failed over automatically; checkout stayed operator-triggered.

> [!WARNING]
>
> ### Common Pitfall
>
> The failover that waited for caches. A team relies on DNS steering with a five-minute time-to-live. During a regional outage, some corporate resolvers keep the old answer for an hour. Test failover from real client networks, not only from the cloud.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how users reach a solution running in two regions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Anycast global balancer | One provider, web traffic, fast failover needed | Seconds to shift; provider-specific |
> | DNS steering with health checks | Several providers or non-web protocols | Portable; minutes to shift, cache effects |
> | Single region with manual DNS failover | Recovery time of hours is acceptable | Cheapest; slow and error-prone |

*Developed as a case:* [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html).

<a id="sec-ingress-and-gateway-api"></a>

## 12.3 Ingress and the Gateway API

Kubernetes clusters need a standard way to receive traffic from outside. This section describes ingress controllers and the Gateway API. <a href="#fig-12-3">Figure 12.3</a> gives the gateway to the platform team and the routes to application teams.



<a id="fig-12-3"></a>

![Gateway API roles: platform team owns the gateway, application teams own their routes](../../assets/diagrams/rendered/ch12-gateway.png)

*Figure 12.3: Gateway API roles: platform team owns the gateway, application teams own their routes*



<a id="sec_12_3_1"></a>

### 12.3.1 Ingress Controllers

**Definition.** An ingress controller is software in a Kubernetes cluster that receives external traffic and routes it to services according to ingress rules.

**Purpose.** It gives clusters a shared entry point for HTTP traffic.

**What it includes.** A controller running in the cluster. A load balancer in front of it. Rules by host and path. TLS certificates. Annotations for features beyond the basic specification, which differ between controllers.

**Why it is needed.** Ingress was the first standard for cluster entry. Its features beyond basic routing live in controller-specific annotations, so moving between controllers means rewriting them.

<a id="sec_12_3_2"></a>

### 12.3.2 The Gateway API

**Definition.** The <span data-term="gateway-api">Gateway API</span> is a Kubernetes API for describing traffic entry and routing, with separate resources for the infrastructure, the gateway and the routes.

**Purpose.** It gives a portable, role-oriented model for cluster traffic.

**What it includes.** GatewayClass resources that select an implementation. Gateway resources that define listeners, addresses and certificates. Route resources for HTTP, gRPC and other protocols. Policies attached to gateways or routes. Support for traffic splitting by weight. Specified in the <span data-source="kubernetes-gateway-api">Kubernetes Gateway API</span> project.

**Why it is needed.** The Gateway API separates the platform team’s gateway from the application teams’ routes. Teams change their own routing without touching shared configuration.

<a id="sec_12_3_3"></a>

### 12.3.3 Moving from Ingress to Gateway

**Definition.** Moving from ingress to gateway is the migration of a cluster’s entry configuration from ingress resources to Gateway API resources.

**Purpose.** It reduces dependence on controller-specific annotations.

**What it includes.** An inventory of ingress rules and annotations. A Gateway API implementation chosen and tested. Routes created alongside existing ingress. Traffic moved host by host. Old controllers removed once unused.

**Why it is needed.** The Kubernetes project’s own NGINX-based ingress controller stopped receiving releases and security fixes in March 2026. Clusters that still run it need a planned move. A planned move is cheaper than an emergency one.

<a id="sec_12_3_4"></a>

### 12.3.4 Where the Cluster Entry Sits

**Definition.** Where the cluster entry sits describes the placement of the cloud load balancer, the gateway and any web protection in front of a cluster.

**Purpose.** It avoids duplicated or missing functions between layers.

**What it includes.** A cloud layer 7 balancer with web protection in front of the gateway. Or a layer 4 balancer passing traffic to a gateway that does all layer 7 work. Private gateways for internal traffic. One public entry per environment.

**Why it is needed.** Two layer 7 components in a row each terminate TLS, add latency and can disagree on timeouts. Decide which layer owns each function.

<a id="sec_12_3_5"></a>

### 12.3.5 Gateway Operations

**Definition.** Gateway operations are the tasks that keep cluster gateways running: upgrades, scaling, certificates and monitoring.

**Purpose.** They keep the shared entry from becoming a single point of failure.

**What it includes.** Gateways with several replicas across zones. Autoscaling on connections and requests. Certificate renewal automated (the *Infrastructure Engineering Handbook*). Metrics on errors and latency per route. Upgrade tests before production.

**Why it is needed.** Every request passes through the gateway. Its failure stops every service behind it, so it needs the same care as the services themselves.

**Example.** In year 2 the order platform moved from an ingress controller to a Gateway API implementation. The platform team owned the gateway; eight service teams owned their own routes.

> [!WARNING]
>
> ### Common Pitfall
>
> Annotation lock-in. A cluster has 140 ingress rules with controller-specific annotations for timeouts and rewrites. When the controller reaches end of life, moving takes three months of rework. Prefer standard resources and record each annotation used.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a cluster receives external HTTP traffic.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Gateway API implementation behind a cloud balancer | New clusters | Portable routes, role separation; newer tooling |
> | Ingress controller | Existing clusters with simple rules | Familiar; annotations and end-of-life risk |
> | Cloud balancer directly to services | Few services, provider-integrated controller | Fewer components; provider-specific configuration |

<a id="sec-api-gateways"></a>

## 12.4 API Gateways in the Traffic Path

API gateways manage APIs for consumers. This section describes where they sit relative to load balancers and cluster gateways. <a href="#fig-12-4">Figure 12.4</a> places consumer-facing API management in front of service routing.



<a id="fig-12-4"></a>

![API gateway placement: consumer-facing management in front of service routing](../../assets/diagrams/rendered/ch12-apigw.png)

*Figure 12.4: API gateway placement: consumer-facing management in front of service routing*



<a id="sec_12_4_1"></a>

### 12.4.1 API Gateways

**Definition.** An API <span data-term="gateway">gateway</span> for consumers is a component that publishes APIs and applies consumer-level controls: authentication, quotas, versions and analytics.

**Purpose.** It manages the relationship between API consumers and the services behind the APIs.

**What it includes.** API definitions and versions. Consumer registration and keys or tokens. Quotas and rate limits per consumer. Request and response transformation. Developer portals. Analytics per consumer and API.

**Why it is needed.** Load balancers and cluster gateways route traffic. API gateways manage consumers. The functions overlap, but the owner and purpose differ.

<a id="sec_12_4_2"></a>

### 12.4.2 Separating API Management from Routing

**Definition.** Separating API management from routing places consumer controls in the API gateway and service routing in the cluster gateway or mesh.

**Purpose.** It keeps each component simple and owned by one team.

**What it includes.** API gateway for external and partner APIs. Cluster gateway for routing to services. Service mesh or internal routing for service-to-service calls (<a href="ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a>). Clear rules for which component handles authentication, limits and retries.

**Why it is needed.** Putting every internal call through the API gateway makes it a bottleneck and a single point of failure. Internal calls rarely need consumer management.

<a id="sec_12_4_3"></a>

### 12.4.3 Gateways for Agents and Models

**Definition.** Gateways for agents and models apply API gateway ideas to calls from AI agents and to model providers.

**Purpose.** They control how agents use tools and how applications use models.

**What it includes.** Model gateways with routing, quotas and cost tracking (<a href="ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a>). For self-hosted models, the Gateway API Inference Extension adds routing that is aware of model server load. Tool gateways that expose enterprise APIs to agents with narrow scopes. Logs of every call. Rate limits tuned to agent behaviour, which can be bursty.

**Why it is needed.** Agents call APIs faster and more often than people. An API built for human-paced clients can be overwhelmed by one agent in a loop.

<a id="sec_12_4_4"></a>

### 12.4.4 Placement and Availability

**Definition.** Placement and availability describe where the API gateway runs and how it survives failures.

**Purpose.** It keeps the API entry as available as the services behind it.

**What it includes.** Managed or self-run gateways in each region the solution uses. Several instances across zones. Configuration replicated between regions. Global entry in front of regional gateways. Degraded modes when analytics or the portal fail.

**Why it is needed.** An API gateway in one region becomes the single point of failure for a multi-region solution. Place it in every region that serves traffic.

<a id="sec_12_4_5"></a>

### 12.4.5 Timeouts and Retries across Layers

**Definition.** Timeouts and retries across layers are the settings for how long each component waits and whether it tries again.

**Purpose.** They prevent one slow service from exhausting every layer in front of it.

**What it includes.** Timeouts that decrease from the outside in. Retries only at one layer and only for safe operations. Budgets for total retries. Idempotency keys for operations that write. The *Software Architecture Handbook*, [Chapter 15](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch15-distributed-workflows-resilience.md#sec-distributed-workflows) (Distributed Workflows and Resilience), covers these patterns.

**Why it is needed.** Retries at four layers multiply. One failed call becomes 81 calls, which turns a slowdown into an outage.

<a id="tbl-12-1"></a>



Table 12.1: Market examples of load balancing and API entry services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Managed load balancers | <span data-product="aws-elastic-load-balancing">Elastic Load Balancing</span>, <span data-product="azure-load-balancer">Azure Load Balancer</span>, <span data-product="azure-application-gateway">Azure Application Gateway</span>, <span data-product="google-cloud-load-balancing">Cloud Load Balancing</span> | Layers supported, global or regional scope and integration with web protection differ |
| Global entry services | <span data-product="aws-global-accelerator">AWS Global Accelerator</span>, <span data-product="azure-front-door">Azure Front Door</span>, <span data-product="google-cloud-load-balancing">Cloud Load Balancing</span> global modes | Anycast or DNS, edge features and failover speed differ |
| DNS steering | <span data-product="amazon-route-53">Amazon Route 53</span> routing policies, <span data-product="google-cloud-dns">Cloud DNS</span> routing policies | Policy types, health checks and record limits differ |
| Gateway API implementations | <span data-product="envoy-gateway">Envoy Gateway</span>, <span data-product="istio">Istio</span>, <span data-product="nginx-gateway-fabric">NGINX Gateway Fabric</span>, <span data-product="traefik">Traefik Proxy</span> | Supported route types, policies and operating model differ |
| API gateways | <span data-product="amazon-api-gateway">Amazon API Gateway</span>, <span data-product="apigee">Apigee</span>, <span data-product="azure-api-management">Azure API Management</span>, <span data-product="kong-gateway">Kong Gateway</span> | Hosting model, portal, policy language and pricing differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s partner and mobile APIs used a managed API gateway in both EU regions. Internal service calls went through the cluster gateway and did not touch the API gateway.

> [!WARNING]
>
> ### Common Pitfall
>
> Retries everywhere. The API gateway, the cluster gateway, the mesh and the client library each try a failed call up to three times in all. A slow inventory service receives 81 calls for each user request and fails completely. Retry at one layer only.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which component handles authentication of external API consumers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | API gateway | Partner and public APIs | Consumer management in one place; gateway in every path |
> | Cluster gateway with identity policies | Internal and first-party clients | Fewer components; less consumer management |
> | Each service | Few services with unusual needs | Full control; repeated work and uneven controls |

<a id="sec-traffic-shaping"></a>

## 12.5 Traffic Shaping and Rate Limits

Traffic does not arrive evenly. This section describes how to shape it and protect services from too much of it. <a href="#fig-12-5">Figure 12.5</a> places limits at the edge, per consumer and per service.



<a id="fig-12-5"></a>

![Traffic shaping layers: limits at the edge, per consumer and per service](../../assets/diagrams/rendered/ch12-shaping.png)

*Figure 12.5: Traffic shaping layers: limits at the edge, per consumer and per service*



<a id="sec_12_5_1"></a>

### 12.5.1 Rate Limiting

**Definition.** <span data-term="rate-limiting">Rate limiting</span> restricts the number of requests a client, consumer or source can make in a period.

**Purpose.** It protects services from overload and abuse and shares capacity fairly.

**What it includes.** Limits per consumer, per address, per API or globally. Algorithms such as token buckets or sliding windows. Responses with status 429 (Too Many Requests, <span data-source="rfc-6585">RFC 6585</span>) and a Retry-After header (<span data-source="rfc-9110">RFC 9110</span>) that tell clients when to retry. Limits enforced at the edge, the API gateway or the service. Shared counters across instances.

**Why it is needed.** Without limits, one client can use all capacity. With limits, a misbehaving client hits its own ceiling and others are unaffected.

<a id="sec_12_5_2"></a>

### 12.5.2 Load Shedding

**Definition.** Load shedding is the deliberate rejection of some requests when a service approaches its capacity.

**Purpose.** It keeps the service working for most requests instead of failing for all.

**What it includes.** Concurrency limits per instance. Priorities that keep checkout and drop recommendations. Fast rejections with clear status codes. Signals from latency or queue depth. Tests under overload.

**Why it is needed.** An overloaded service that accepts every request gets slower until it fails for everyone. Rejecting some requests early keeps the rest fast.

<a id="sec_12_5_3"></a>

### 12.5.3 Traffic Splitting

**Definition.** Traffic splitting sends a share of requests to different versions or regions by weight.

**Purpose.** It allows gradual releases and gradual moves between regions.

**What it includes.** Weights at the global balancer, gateway or mesh. Canary releases with a small share. Region moves in steps. Rules based on headers for testing. Metrics compared between versions.

**Why it is needed.** Moving all traffic at once tests everything at full load. Moving in steps finds problems while only a few users are affected.

<a id="sec_12_5_4"></a>

### 12.5.4 Protecting Against Bursts

**Definition.** Protecting against bursts is the set of measures that absorb short peaks: queues, caches, warm capacity and scheduled scaling.

**Purpose.** It handles known peaks, such as sales and promotions, without overload.

**What it includes.** Queues for work that can wait, such as confirmation emails. Caches for popular reads. Capacity scaled before planned events. Virtual waiting rooms for extreme peaks. Quotas reviewed before peaks (<a href="ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a>).

**Why it is needed.** Autoscaling reacts in minutes. A promotion email to two million customers creates a peak in seconds. Scale before known events, not during them.

<a id="sec_12_5_5"></a>

### 12.5.5 Bots and Abusive Traffic

**Definition.** Bots and abusive traffic are automated requests that scrape, test stolen credentials, hoard stock or overload services.

**Purpose.** Identifying them keeps capacity for real customers.

**What it includes.** Bot management at the edge. Limits on login and checkout attempts. Challenges for suspicious clients. Separate limits for known good bots and partners. Monitoring of traffic patterns. Controls are described in the *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture).

**Why it is needed.** During promotions, bots can be a large share of traffic. Capacity bought for customers ends up serving scripts.

**Example.** For Black Friday, the retailer scaled the order platform to planned capacity six hours before the start and limited bots at the edge. Confirmation emails went to a queue and could lag by an hour without harm.

> [!WARNING]
>
> ### Common Pitfall
>
> Scaling during the peak. A promotion starts at 08:00 and autoscaling begins adding nodes at 08:02. New nodes are ready at 08:09; checkout errors peak in between. Scale before known events.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a service protects itself from more traffic than it can serve.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rate limits per consumer and load shedding by priority | Shared services with many clients | Fair and stable; limits to tune |
> | Queue requests that can wait | Work without immediate answers | Absorbs peaks; delayed results |
> | Scale without limits | Rare, cost-insensitive cases | Simple; cost and quota surprises |

<a id="sec-shifting-checkout-traffic"></a>

## 12.6 Worked Example — Shifting Checkout Traffic between Regions

**Context and constraints.** The first regional failover test in month 14 took 5 hours 40 minutes against a 4-hour target (<a href="ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>). One of the manual steps was a DNS change for the order platform’s public name. The second region then ran a full-size standby cluster. After the review in month 19, it kept a third of the primary’s nodes to save cost (<a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>). Checkout wrote to the database, so traffic could move only after the replica in the second region was promoted.

**Approach.** The architect designed the traffic path for the move between regions.

<a id="tbl-12-2"></a>



Table 12.2: The retailer’s traffic failover between regions, as run after the first drill

| Traffic | Failover | Steps |
|:---|:---|:---|
| Static pages and images | Automatic at the CDN | Immediate |
| Catalogue reads | Automatic at the global balancer on regional health | Immediate |
| Checkout and account writes | Operator command after database promotion | 10 %, 50 %, 100 %, with checks between steps (added after the first drill) |
| Partner and mobile APIs | Operator command, same as checkout | Same steps |
| Store systems | Follow the order platform’s address | Through the global address |



**Decisions.** A global anycast balancer replaced the DNS change. One runbook command moved checkout weights; the first version moved them all at once. The design expected the standby cluster to scale up before the first step, but the runbook had no step for it. The CDN ended client TLS, applied web protection and opened new TLS connections to the origin. The global and regional balancers worked at layer 4 and passed that TLS through to the gateway, so the gateway was the only layer 7 component in the region (<a href="#sec_12_3_4">Section 12.3.4</a>). The gateway owned routing and timeouts. Only the client library retried. <a href="#fig-12-6">Figure 12.6</a> follows checkout moving between regions and the first drill without scaling.



<a id="fig-12-6"></a>

![Shifting checkout between regions. Dashed arrows: the first drill without scaling and the fix](../../assets/diagrams/rendered/ch12-shift.png)

*Figure 12.6: Shifting checkout between regions. Dashed arrows: the first drill without scaling and the fix*



**Failure scenario.** In the first drill, in month 20, the runbook command moved 100 % of checkout traffic at once. The standby cluster had a third of the primary’s nodes. Autoscaling added nodes over 12 minutes, and checkout returned errors to about a fifth of customers during that time.

**Outcome.** The runbook gained a step that scaled the standby cluster to full size before traffic moved. Scaling started at the failover decision, in parallel with database promotion. Weights then shifted in three steps. The next drill moved checkout in 15 minutes with no errors above normal. In the year 3 regional outage, the traffic shift was not the slow part; the database promotion and the decision took most of the time (<a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>).

> [!NOTE]
>
> ### Review Checklist — Load Balancing and Traffic Management
>
> - □ Each layer of the traffic path has one documented job and owner.
> - □ Readiness checks test what each instance needs to serve, not the whole system.
> - □ Multi-region solutions have a global entry that does not depend on manual DNS changes.
> - □ Traffic for writing paths moves only after the database is ready.
> - □ Cluster entry uses standard resources; controller-specific features are recorded.
> - □ External APIs go through an API gateway in every region that serves traffic.
> - □ Timeouts decrease from the outside in, and only one layer retries.
> - □ Rate limits and load shedding protect shared services; capacity is raised before known peaks.

*Developed as a case:* [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html).

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- Layer 4 balancing routes connections; layer 7 balancing routes requests and terminates TLS.
- Health checks must reflect real readiness without failing all backends on one shared problem.
- Global balancing turns two regions into one service; writing traffic moves under control, after the data.
- The Gateway API separates the platform’s gateway from teams’ routes and reduces lock-in to annotations.
- Rate limits, shedding and step-by-step shifts keep overload and moves from becoming outages.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  Which layer of your traffic path terminates TLS, and why there?
2.  What does each of your health checks actually test?
3.  How long would it take to move your most important service to another region today?
4.  How many layers retry a failed call in your busiest path?
5.  Which of your services would fail first during a sudden peak, and what protects it?

<a id="sec_12_8"></a>

## 12.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): traffic management in solution designs.
- *Software Architecture Handbook*, [Chapter 15](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch15-distributed-workflows-resilience.md#sec-distributed-workflows) (Distributed Workflows and Resilience): timeouts, retries and idempotency.
- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): edge protection and bot controls.
- <span data-source="kubernetes-gateway-api">Kubernetes Gateway API</span>: the specification and its implementations.

---

← [11. Connectivity Patterns](ch11-connectivity-patterns.md) · [Contents](../../README.md) · [13. DNS, CDN and Edge Delivery](ch13-dns-cdn-and-edge.md) →
