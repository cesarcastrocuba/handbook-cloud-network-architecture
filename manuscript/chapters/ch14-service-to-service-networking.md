← [13. DNS, CDN and Edge Delivery](ch13-dns-cdn-and-edge.md) · [Contents](../../README.md) · [15. Availability and Multi-Zone Design](ch15-availability-and-multi-zone.md) →

<a id="sec-service-networking"></a>

# 14. Service-to-Service Networking

Inside a solution, services call each other far more often than users call the solution. This traffic between services, inside clusters and across them, carries most of the solution’s work and most of its failures. This chapter describes east-west traffic and the service mesh. It covers networking based on eBPF, service discovery and network policies. It closes with how the retailer introduced a mesh without stopping delivery.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Services inside a cluster can all reach each other, and an attacker in one could reach them all.
> - Security requires encryption and identity for traffic between services.
> - Teams want gradual releases, retries and metrics for internal calls without changing every service.
> - Services in several clusters or regions must find and call each other.
> - A team proposes a service mesh and nobody knows what it would cost to run.

> [!TIP]
>
> ### Key Takeaway
>
> Service-to-service traffic is designed with identity, not addresses, as the basis for trust. Network policies deny by default and allow only the calls the design needs. A mesh or eBPF data plane adds encryption, identity and telemetry where the solution needs them, introduced gradually. Discovery works across clusters and regions without hard-coded addresses.

<a id="sec-east-west-traffic"></a>

## 14.1 East-West Traffic

Traffic between services inside a data centre or cloud is called east-west. This section describes its characteristics. <a href="#fig-14-1">Figure 14.1</a> contrasts users entering once with services calling each other many times.



<a id="fig-14-1"></a>

![East-west and north-south traffic: users enter once, services call each other many times](../../assets/diagrams/rendered/ch14-eastwest.png)

*Figure 14.1: East-west and north-south traffic: users enter once, services call each other many times*



<a id="sec_14_1_1"></a>

### 14.1.1 East-West Traffic

**Definition.** <span data-term="east-west-traffic">East-west traffic</span> is the traffic between services, workloads and data stores inside an environment, as opposed to traffic entering or leaving it.

**Purpose.** It is where most of a solution’s calls happen.

**What it includes.** Calls between services in a cluster. Calls between clusters and accounts. Calls from services to databases, caches and queues. Replication between data stores. Much higher volume than user traffic.

**Why it is needed.** The retailer’s checkout made about nine service calls and four database writes per order (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>). Each user request produced many east-west calls, each with its own latency and failure.

<a id="sec_14_1_2"></a>

### 14.1.2 Trust Inside the Environment

**Definition.** Trust inside the environment is the question of whether services trust each other because they share a network.

**Purpose.** It decides how far an attacker can move after one compromise.

**What it includes.** Flat networks where every service reaches every other. Segmented networks with policies. Identity-based trust where each call is authenticated. Zero trust principles applied to workloads (<a href="ch11-connectivity-patterns.md#sec-connectivity-patterns">Chapter 11</a>).

**Why it is needed.** Attackers who compromise one service try to reach others. A flat cluster network gives them every service at once.

<a id="sec_14_1_3"></a>

### 14.1.3 Latency Between Services

**Definition.** Latency between services is the time added by each call, including network, encryption and proxies.

**Purpose.** It adds up across chains of calls and sets the solution’s response time.

**What it includes.** Network round trips within a zone, across zones and across regions. Encryption overhead. Proxy hops added by meshes. Serialisation and connection setup. Measurement per call path.

**Why it is needed.** A call chain of five services, each adding five milliseconds, costs 25 milliseconds before any work. Designs keep chains short and calls within a zone where possible.

<a id="sec_14_1_4"></a>

### 14.1.4 Encryption Between Services

**Definition.** Encryption between services protects traffic inside the environment from interception and tampering.

**Purpose.** It removes reliance on the privacy of the internal network.

**What it includes.** TLS on each connection. Mutual TLS with identities on both sides. Certificates issued and rotated automatically. Encryption provided by the application, the mesh or the network layer.

**Why it is needed.** Many regulations and enterprise policies now expect encryption inside the network, not only at its edge. Doing it in every application is slow and uneven; platforms do it more consistently.

<a id="sec_14_1_5"></a>

### 14.1.5 Cross-Zone and Cross-Cluster Traffic

**Definition.** Cross-zone and cross-cluster traffic is the east-west traffic that crosses failure domains or cluster boundaries.

**Purpose.** It carries both resilience and cost.

**What it includes.** Calls spread across zones for resilience. Charges for traffic between zones in some providers. Topology-aware routing that prefers the same zone. Gateways or meshes for traffic between clusters.

**Why it is needed.** Spreading calls evenly across zones gives resilience and also cross-zone charges. Preferring the same zone, with fallback to others, gives most of both benefits.

**Example.** The order platform had 38 services from eight teams in year 2. In its first year, every pod could reach every other pod in the cluster.

> [!WARNING]
>
> ### Common Pitfall
>
> The flat cluster. A vulnerability in a recommendation service lets an attacker run code in its pod. From there they can reach the payment adapter and the customer database directly. Deny east-west traffic by default.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how traffic between services is encrypted.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Platform-provided mutual TLS (mesh or network layer) | Many services, consistent policy needed | Uniform and automatic; platform to run |
> | TLS in each application | Few services, mature teams | No platform; uneven implementation |
> | Network encryption between nodes only | Encryption required, identity not yet | Simple; no service identity |

*Developed as a case:* [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html).

<a id="sec-service-mesh"></a>

## 14.2 Service Mesh

A service mesh moves networking functions out of services and into the platform. This section describes what it provides and costs. <a href="#fig-14-2">Figure 14.2</a> shows the data plane in every path and the control plane distributing identity and policy.



<a id="fig-14-2"></a>

![Service mesh: data plane in every path, control plane distributing identity and policy](../../assets/diagrams/rendered/ch14-mesh.png)

*Figure 14.2: Service mesh: data plane in every path, control plane distributing identity and policy*



<a id="sec_14_2_1"></a>

### 14.2.1 Service Mesh

**Definition.** A <span data-term="service-mesh">service mesh</span> is an infrastructure layer that handles service-to-service communication: identity, encryption, routing, retries and telemetry.

**Purpose.** It gives consistent networking functions to every service without code changes.

**What it includes.** A data plane that intercepts traffic, as sidecar proxies per pod or as shared node-level proxies. A control plane that distributes certificates, policies and routes. Mutual TLS between services. Traffic splitting and retries. Metrics and traces for every call. Security guidance is given in <span data-source="nist-sp-800-204a">NIST SP 800-204A</span>.

**Why it is needed.** Without a mesh, every team implements retries, encryption and metrics in its own way. With one, the platform does them once.

<a id="sec_14_2_2"></a>

### 14.2.2 Workload Identity in the Mesh

**Definition.** Workload identity in the mesh is the cryptographic identity each service receives, used to authenticate and authorize calls.

**Purpose.** It makes trust depend on who a service is, not where it runs.

**What it includes.** Identities tied to service accounts. Certificates issued and rotated automatically, often in the <span data-source="spiffe">SPIFFE</span> format. Policies that allow calls by identity. Identities that work across clusters. See also <span data-term="workload-identity">workload identity</span> for cloud access (<a href="ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a>).

**Why it is needed.** Addresses change as pods move. Identities stay with the service, so policies written on identity survive scaling and moves.

<a id="sec_14_2_3"></a>

### 14.2.3 Traffic Management in the Mesh

**Definition.** Traffic management in the mesh is the control of internal calls: routing, splitting, retries, timeouts and circuit breaking.

**Purpose.** It allows gradual releases and resilient calls between services.

**What it includes.** Routing rules by header or version. Weighted splits for canary releases. Timeouts and retries per route. Circuit breakers that stop calls to failing services. Fault injection for tests.

**Why it is needed.** Retries in the mesh must be coordinated with retries elsewhere (<a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>). One layer retries; the others do not.

<a id="sec_14_2_4"></a>

### 14.2.4 Sidecar and Sidecarless Models

**Definition.** Sidecar and sidecarless models describe whether the mesh runs a proxy next to every service instance or shares proxies per node.

**Purpose.** It sets the mesh’s resource cost and operational burden.

**What it includes.** Sidecars: one proxy per pod, full layer 7 features, memory and CPU per pod, restarts for upgrades. Sidecarless: node-level proxies for encryption and identity, optional layer 7 proxies per service or namespace. eBPF-based data planes (next section).

**Why it is needed.** Sidecars made early meshes expensive and hard to upgrade. Sidecarless modes reduce cost and let teams adopt encryption first and layer 7 features later.

<a id="sec_14_2_5"></a>

### 14.2.5 The Cost of a Mesh

**Definition.** The cost of a mesh is the resources, latency and operational work it adds.

**Purpose.** It makes the mesh decision an explicit trade-off.

**What it includes.** CPU and memory for proxies. Added latency per hop. Control plane operation and upgrades. Skills to debug traffic through proxies. Certificate authority operation. Effects on every service when the mesh fails.

**Why it is needed.** A mesh is shared infrastructure in every call. It needs a platform team that can run it and a clear reason to have it.

**Example.** In year 2 the security strategy required mutual TLS between services handling customer data by the end of year 3. The order platform chose a sidecarless mesh, adopting encryption first.

> [!WARNING]
>
> ### Common Pitfall
>
> The mesh nobody can debug. A team installs a mesh with every feature enabled. A timeout setting in the mesh conflicts with the gateway’s, and nobody can tell which layer drops requests. Adopt features one at a time and document where each function lives.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a solution adopts a service mesh.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Adopt, sidecarless, encryption and identity first | Encryption and identity required across many services | Consistent security; platform skills needed |
> | Adopt, sidecar model with full features | Advanced routing needed everywhere | Rich features; cost per pod |
> | Do not adopt; network policies and application TLS | Few services or no platform team | Fewer moving parts; uneven controls |

*Developed as a case:* [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html).

<a id="sec-ebpf-networking"></a>

## 14.3 eBPF-Based Networking

eBPF lets networking functions run inside the operating system kernel. This section describes how it changes cluster networking. <a href="#fig-14-3">Figure 14.3</a> shows kernel functions replacing proxies and long rule chains.



<a id="fig-14-3"></a>

![eBPF networking: functions in the kernel instead of proxies and long rule chains](../../assets/diagrams/rendered/ch14-ebpf.png)

*Figure 14.3: eBPF networking: functions in the kernel instead of proxies and long rule chains*



<a id="sec_14_3_1"></a>

### 14.3.1 eBPF

**Definition.** <span data-term="ebpf">eBPF</span> is a technology that runs sandboxed programs inside the operating system kernel, triggered by events such as network packets.

**Purpose.** It allows fast, programmable networking, security and observability without changing applications.

**What it includes.** Programs verified before loading. Hooks on network interfaces, sockets and system calls. Maps that share data with user space. Used by container network plugins, load balancers and monitoring tools. The technology is described at <span data-source="ebpf-io">ebpf.io</span>.

**Why it is needed.** Traditional cluster networking used long chains of firewall rules that slowed down as clusters grew. eBPF replaces them with efficient lookups in the kernel.

<a id="sec_14_3_2"></a>

### 14.3.2 eBPF Network Plugins

**Definition.** eBPF network plugins are container network interfaces that use eBPF for pod networking, load balancing and policy.

**Purpose.** They give scalable cluster networking with built-in policy.

**What it includes.** Pod connectivity and routing. Service load balancing in the kernel. Network policies by label and identity. Encryption between nodes. Bandwidth management.

**Why it is needed.** An eBPF plugin can replace several components: the network plugin, kube-proxy and parts of a mesh. Fewer components mean fewer things to upgrade.

<a id="sec_14_3_3"></a>

### 14.3.3 Flow Visibility

**Definition.** Flow visibility is the recording of which services talk to which, with volumes and verdicts.

**Purpose.** It shows real traffic before policies are written and when they block something.

**What it includes.** Flow logs per pod and service. Policy verdicts: allowed or denied. Maps of service dependencies. Export to observability tools (<a href="ch17-performance-capacity-and-observability.md#sec-performance-capacity">Chapter 17</a>).

**Why it is needed.** Network policies written without flow data either block real traffic or allow too much. Flow visibility shows what the services actually do.

<a id="sec_14_3_4"></a>

### 14.3.4 eBPF as a Mesh Data Plane

**Definition.** eBPF as a mesh data plane uses kernel programs for encryption, identity and layer 4 policy, with proxies only for layer 7 features.

**Purpose.** It reduces the cost of a mesh.

**What it includes.** Encryption between nodes or per connection. Identity-aware policies. Layer 7 proxies per node for services that need them. Integration with the Gateway API (<a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>).

**Why it is needed.** For many solutions, encryption, identity and layer 4 policy are most of what they need from a mesh. eBPF data planes provide them with little overhead.

<a id="sec_14_3_5"></a>

### 14.3.5 Operating eBPF Platforms

**Definition.** Operating eBPF platforms covers the kernel versions, upgrades and skills that eBPF networking requires.

**Purpose.** It keeps a powerful but low-level technology reliable.

**What it includes.** Supported kernel versions on all nodes. Upgrade testing. Tools for inspecting programs and maps. Skills in the platform team. Vendor or community support.

**Why it is needed.** eBPF problems surface as networking problems on specific kernels. Standard node images, set by the infrastructure standards, reduce surprises (the *Infrastructure Engineering Handbook*).

<a id="tbl-14-1"></a>



Table 14.1: Market examples of service meshes and eBPF network plugins (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Service meshes | <span data-product="consul">Consul</span>, <span data-product="istio">Istio</span>, <span data-product="linkerd">Linkerd</span> | Sidecar or sidecarless modes, multi-cluster support and operating effort differ |
| eBPF network plugins | <span data-product="calico">Calico</span>, <span data-product="cilium">Cilium</span> | Policy model, encryption, mesh features and observability differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s shared clusters used an eBPF network plugin from year 2. Its flow logs showed the real call graph of the order platform.

> [!WARNING]
>
> ### Common Pitfall
>
> Policies from the diagram. A team writes network policies from the design diagram. Three calls that the diagram missed, including a health aggregator, break in production. Write policies from observed flows and check them against the design.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what provides encryption and identity between services in a cluster.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | eBPF plugin with mesh features | New clusters, layer 4 needs mostly | Low overhead; layer 7 features limited |
> | Full service mesh | Rich layer 7 routing needed | Complete features; more to run |
> | Application TLS | No platform support | No dependency; uneven |

*Developed as a case:* [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html).

<a id="sec-service-discovery"></a>

## 14.4 Service Discovery

Services need to find each other. This section describes discovery inside and across clusters. <a href="#fig-14-4">Figure 14.4</a> shows order services finding each other through cluster DNS and reaching other platforms through events, not direct calls.



<a id="fig-14-4"></a>

![Service discovery at the retailer: cluster DNS inside the cluster, events across platforms, no direct calls between clusters](../../assets/diagrams/rendered/ch14-discovery.png)

*Figure 14.4: Service discovery at the retailer: cluster DNS inside the cluster, events across platforms, no direct calls between clusters*



<a id="sec_14_4_1"></a>

### 14.4.1 Service Discovery

**Definition.** Service discovery is the mechanism by which a service finds the current addresses of the services it calls.

**Purpose.** It lets instances come and go without configuration changes.

**What it includes.** Cluster DNS with names per service. Registries that track instances and health. Client-side or server-side load balancing. Updates as instances scale.

**Why it is needed.** Hard-coded addresses break with every move. Discovery makes them unnecessary.

<a id="sec_14_4_2"></a>

### 14.4.2 Discovery Inside a Cluster

**Definition.** Discovery inside a cluster uses the cluster’s own service names and endpoints.

**Purpose.** It gives simple, built-in discovery for services in one cluster.

**What it includes.** Service objects with stable names and virtual addresses. Endpoints updated as pods change. Headless services for direct pod addresses. DNS caching on nodes.

**Why it is needed.** Within one cluster, built-in discovery is enough. The question is what happens across clusters.

<a id="sec_14_4_3"></a>

### 14.4.3 Discovery Across Clusters

**Definition.** Discovery across clusters lets a service in one cluster find services in another.

**Purpose.** It supports solutions spread over clusters, regions or providers.

**What it includes.** Multi-cluster service APIs that export services. Mesh federation with shared identity. Shared DNS zones for cross-cluster names. Gateways between clusters.

**Why it is needed.** Cross-cluster calls add latency and dependency. Designs keep tightly coupled services in one cluster and use cross-cluster discovery for looser links.

<a id="sec_14_4_4"></a>

### 14.4.4 Discovery of Managed Services

**Definition.** Discovery of managed services is how workloads find databases, queues and other managed services.

**Purpose.** It connects workloads to services outside the cluster.

**What it includes.** DNS names of managed services, private by endpoint (<a href="ch11-connectivity-patterns.md#sec-connectivity-patterns">Chapter 11</a>). Configuration injected at deployment. Secrets for credentials, or workload identity where supported. Names stable across failovers.

**Why it is needed.** When a managed database fails over, its name should stay the same. Workloads that cache addresses rather than names keep calling the old instance.

<a id="sec_14_4_5"></a>

### 14.4.5 Discovery and Failover

**Definition.** Discovery and failover describe how discovery reacts when instances, zones or regions fail.

**Purpose.** It ensures calls move to healthy instances quickly.

**What it includes.** Health-based endpoint removal. DNS time-to-live values. Locality preferences with fallback. Connection draining. Client behaviour with stale caches.

**Why it is needed.** Discovery that removes failed instances in seconds is worth little if clients cache answers for minutes. Check client settings, not only the platform.

**Example.** The order platform’s services found each other through cluster DNS. The data platform consumed order events through the shared integration platform, not by calling order services directly.

> [!WARNING]
>
> ### Common Pitfall
>
> The cached address. A service resolves its database’s name once at start-up and keeps the address. After a database failover, it keeps calling the old address until restarted. Use names and respect time-to-live values.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how two clusters’ services call each other.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Through gateways with exported services | Loose coupling, separate teams | Clear boundaries; extra hop |
> | Mesh federation with shared identity | Tight integration needed | Direct calls with identity; complex setup |
> | Events through an integration platform | Asynchronous links | Decoupled; delay and event design |

<a id="sec-network-policies"></a>

## 14.5 Network Policies

Network policies decide which workloads may talk to which. This section describes how solutions use them. <a href="#fig-14-5">Figure 14.5</a> starts from default deny and allows only the calls the design needs.



<a id="fig-14-5"></a>

![Network policies: default deny, then allow the calls the design needs](../../assets/diagrams/rendered/ch14-netpol.png)

*Figure 14.5: Network policies: default deny, then allow the calls the design needs*



<a id="sec_14_5_1"></a>

### 14.5.1 Network Policies

**Definition.** A <span data-term="network-policy">network policy</span> is a rule that allows or denies traffic between workloads based on labels, namespaces, identities or addresses.

**Purpose.** It limits which workloads can communicate.

**What it includes.** Policies by label and namespace in Kubernetes. Ingress and egress rules. Default deny per namespace. Extended policies by identity, DNS name or layer 7 attributes in some plugins. Cloud security groups for virtual machines.

**Why it is needed.** Network policies are the simplest form of east-west segmentation. They work without a mesh and complement one.

<a id="sec_14_5_2"></a>

### 14.5.2 Default Deny

**Definition.** Default deny means that workloads cannot send or receive traffic unless a policy allows it.

**Purpose.** It turns segmentation from optional to standard.

**What it includes.** A deny-all policy in every namespace. Allowances for DNS and telemetry. Policies per service for its callers and its dependencies. Templates in reference designs (Chapter 4). Guardrails that reject namespaces without default deny.

**Why it is needed.** Allow lists are only effective when the default is deny. Without it, a missing policy means everything is allowed.

<a id="sec_14_5_3"></a>

### 14.5.3 Egress Control

**Definition.** Egress control limits which external destinations workloads can reach.

**Purpose.** It reduces data exfiltration and calls to unapproved services.

**What it includes.** Egress policies by DNS name or address. Central egress gateways or firewalls. Allow lists per solution. Logs of denied destinations. Controls for model providers and external APIs.

**Why it is needed.** A compromised workload with open egress can send data anywhere. Egress control limits it to destinations the design needs.

<a id="sec_14_5_4"></a>

### 14.5.4 Policies as Code

**Definition.** Policies as code means network policies are written, reviewed and deployed with the solution’s other code.

**Purpose.** It keeps policies in step with services.

**What it includes.** Policies in the service’s repository. Review with the service’s changes. Tests that check required calls are allowed. Deployment through the same pipeline (the *Infrastructure Engineering Handbook*).

**Why it is needed.** Policies kept separately drift from the services. Policies deployed with each service change when the service changes.

<a id="sec_14_5_5"></a>

### 14.5.5 Layers of Segmentation

**Definition.** Layers of segmentation are the combination of account boundaries, network segments, network policies and identity policies.

**Purpose.** They give defence in depth.

**What it includes.** Accounts per environment and solution. Subnets and route tables (<a href="ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">Chapter 10</a>). Network policies in clusters. Mutual TLS and authorization by identity. Each layer catches what others miss.

**Why it is needed.** No single layer is complete. Account boundaries stop the widest damage; identity policies stop the narrowest.

**Example.** From year 2, the retailer’s reference designs included default deny, DNS and telemetry allowances and egress allow lists for every namespace.

> [!WARNING]
>
> ### Common Pitfall
>
> The forgotten DNS rule. A team applies default deny to a namespace and forgets to allow DNS. Every service fails to resolve names and the namespace goes down. Include DNS and telemetry allowances in the default template.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how strictly egress from clusters is controlled.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Allow lists per namespace by DNS name | Sensitive solutions | Strong control; lists to maintain |
> | Central egress gateway with logging | Many solutions, shared control | Visibility; gateway capacity |
> | Open egress with monitoring | Early stages only | Simple; exfiltration risk |

*Developed as a case:* [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html).

<a id="sec-introducing-a-mesh"></a>

## 14.6 Worked Example — Introducing a Mesh without Stopping Delivery

**Context and constraints.** In year 2 the order platform had 38 services from eight teams, released several times a week. The security strategy required mutual TLS between services handling customer data by the end of year 3. Peak season started in month 22, and no release freeze was acceptable.

**Approach.** The architect planned the mesh in stages, namespace by namespace.

<a id="tbl-14-2"></a>



Table 14.2: Stages of the retailer’s service mesh rollout

| Stage | Change | Duration |
|:---|:---|:---|
| 1 | eBPF plugin flow logs on; call graph compared with the design | 3 weeks |
| 2 | Default deny network policies from observed flows | 4 weeks |
| 3 | Sidecarless mesh installed; mutual TLS permissive per namespace | 6 weeks |
| 4 | Mutual TLS strict per namespace, after flow checks | 8 weeks |
| 5 | Layer 7 routing only for services needing canary releases | Ongoing |



**Decisions.** Teams kept releasing during every stage. Strict mode needed a flow check showing no plain-text callers. <a href="#fig-14-6">Figure 14.6</a> shows the staged rollout, the strict-mode outage and the added check.



<a id="fig-14-6"></a>

![Mesh rollout in stages. Dashed arrows: the strict-mode outage and the added check](../../assets/diagrams/rendered/ch14-meshrollout.png)

*Figure 14.6: Mesh rollout in stages. Dashed arrows: the strict-mode outage and the added check*



**Failure scenario.** Strict mode on the inventory namespace broke a monthly stock reconciliation export to replenishment. The export job ran in the data platform’s cluster, outside the mesh, and sent plain-text calls. The flow check had covered only one week, and the job ran once a month. The export failed for 40 minutes before operators reverted the namespace to permissive mode.

**Outcome.** The flow check window became 35 days, covering monthly jobs. Callers outside the mesh received mesh identities through a gateway or an exception with an end date. The 38 services ran in strict mode by month 24, without a release freeze. Two exceptions remained and closed in year 3.

> [!NOTE]
>
> ### Review Checklist — Service-to-Service Networking
>
> - □ East-west traffic is denied by default and allowed per call path.
> - □ Service-to-service traffic handling customer data uses mutual TLS with workload identities.
> - □ Mesh features are adopted one at a time, and each function’s layer is documented.
> - □ Network policies come from observed flows and are checked against the design.
> - □ Discovery uses names, and clients respect time-to-live values.
> - □ Egress is limited to destinations the design needs.
> - □ Policies are deployed with the services they protect.
> - □ Flow checks before strict modes cover monthly and quarterly jobs.

*Developed as a case:* [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html).

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- East-west traffic carries most of a solution’s calls and most of an attacker’s movement.
- Identity, not addresses, is the basis of trust between services.
- A mesh brings encryption, identity and traffic control at a cost; sidecarless and eBPF modes lower it.
- Discovery must work across clusters and failovers, with clients that respect time-to-live values.
- Default deny network policies, written from observed flows, are the simplest segmentation.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  Can any pod in your clusters reach any other?
2.  Which of your services encrypt their calls to other services, and how?
3.  Who would run a service mesh in your organization?
4.  Do your network policies come from design diagrams or from observed flows?
5.  How long does your flow history go back?

<a id="sec_14_8"></a>

## 14.8 Further Reading

- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): segmentation and east-west controls.
- *Security Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture) (Zero Trust Architecture in Depth): identity-based trust.
- *Software Architecture Handbook*, [Chapter 15](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch15-distributed-workflows-resilience.md#sec-distributed-workflows) (Distributed Workflows and Resilience): resilient calls between services.
- <span data-source="nist-sp-800-204a">NIST SP 800-204A</span>: secure microservices with a service mesh.

---

← [13. DNS, CDN and Edge Delivery](ch13-dns-cdn-and-edge.md) · [Contents](../../README.md) · [15. Availability and Multi-Zone Design](ch15-availability-and-multi-zone.md) →
