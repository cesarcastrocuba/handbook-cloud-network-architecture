← [10. Virtual and Data Centre Network Design](ch10-virtual-and-data-centre-network-design.md) · [Contents](../../README.md) · [12. Load Balancing and Traffic Management](ch12-load-balancing.md) →

<a id="sec-connectivity-patterns"></a>

# 11. Connectivity Patterns

Solutions talk to other networks: other accounts, managed services, partners, sites and remote users. Each connection is a path that must be designed for capacity, failure and security. This chapter describes peering and transit between networks and private access to managed services. It covers site-to-site and user VPNs, zero trust network access and the use of dedicated links in solution designs. It closes with private access to the retailer’s model endpoints. The enterprise WAN and interconnect strategy belongs to the *Enterprise Cloud Strategy Handbook*, Chapters <a href="#sec-connectivity-patterns">11</a> and 12; this chapter covers how solutions use them.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution must reach a managed service without crossing the internet.
> - Partners or suppliers need access to a solution’s APIs or systems.
> - Remote users and administrators reach internal applications through a VPN that everyone shares.
> - A design depends on a dedicated link and nobody knows what happens when it fails.
> - Private endpoints work in one region and fail in another.

> [!TIP]
>
> ### Key Takeaway
>
> Each connection in a solution is chosen from a small set of patterns: transit through the hub, private endpoints, VPNs, zero trust access for users and dedicated links. Private by default means services are reached over private addresses with public access disabled. Every path has a capacity, a failure behaviour and a DNS design, tested in each region the solution uses.

<a id="sec-peering-and-transit"></a>

## 11.1 Peering and Transit

Networks inside clouds connect by peering or through transit hubs. This section describes the options and when each fits. <a href="#fig-11-1">Figure 11.1</a> shows the regional hub routing between spokes through three route tables, with no route between production and non-production.



<a id="fig-11-1"></a>

![Transit through a regional hub: three route tables, and no route between production and non-production](../../assets/diagrams/rendered/ch11-transit.png)

*Figure 11.1: Transit through a regional hub: three route tables, and no route between production and non-production*



<a id="sec_11_1_1"></a>

### 11.1.1 Network Peering

**Definition.** Network peering connects two virtual networks directly so that their resources communicate over private addresses.

**Purpose.** It gives low-latency, private connectivity between a pair of networks.

**What it includes.** A direct connection between two networks, in one region or across regions. No transitive routing: A to B and B to C does not give A to C. Non-overlapping ranges required. Charges for traffic across regions and sometimes across zones.

**Why it is needed.** Peering is simple for a few networks. With dozens, the number of pairs grows quickly and becomes hard to manage.

<a id="sec_11_1_2"></a>

### 11.1.2 Transit through a Hub

**Definition.** Transit through a hub connects many networks to a central routing point that decides which can reach which.

**Purpose.** It scales connectivity to many accounts with central control.

**What it includes.** Spokes attached to a transit service (<a href="ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">Chapter 10</a>). Route tables that separate environments and trust zones. Central inspection. Attachments to on-premises links and other regions. Per-attachment and per-gigabyte charges.

**Why it is needed.** Transit is the default for enterprise landing zones. Direct peering remains useful for very high traffic between two networks where hub charges or latency matter.

<a id="sec_11_1_3"></a>

### 11.1.3 Connecting Regions

**Definition.** Connecting regions links hubs or networks in two regions so that solutions can replicate data and fail over.

**Purpose.** It provides the paths that multi-region designs need.

**What it includes.** Peering between regional hubs over the provider’s backbone. Capacity for replication and recovery traffic (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>). Routing that prefers local paths. Charges for traffic between regions.

**Why it is needed.** Cross-region paths carry replication all the time and recovery traffic during failover. Size them for the second, not only the first.

<a id="sec_11_1_4"></a>

### 11.1.4 Connecting Providers

**Definition.** Connecting providers links networks in different clouds for solutions that span them.

**Purpose.** It allows multi-cloud solutions with private paths.

**What it includes.** Links through colocation hubs and cloud exchanges. Provider-to-provider interconnect services. VPN tunnels over the internet as a lower-capacity option. Address plans without overlaps across providers. The *Enterprise Cloud Strategy Handbook*, <a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a> (Connecting Sites and Clouds), describes the enterprise options.

**Why it is needed.** Paths between providers add latency and charges on both sides. Keep chatty traffic within one provider and cross only with batches or events.

<a id="sec_11_1_5"></a>

### 11.1.5 Segmentation in Transit

**Definition.** Segmentation in transit is the use of route tables, firewalls and policies to keep zones apart as traffic crosses the hub.

**Purpose.** It stops a compromised spoke from reaching every other network.

**What it includes.** Separate route tables for production, non-production and shared services. Firewalls between trust zones. Deny by default for new attachments. Regular review of routes.

**Why it is needed.** A hub with one flat route table connects everything to everything. That is convenient and dangerous.

**Example.** The retailer’s regional hubs used three route tables: production, non-production and shared services. A production spoke could reach shared services and colocation, but not non-production spokes.

> [!WARNING]
>
> ### Common Pitfall
>
> The peering web. Teams peer accounts directly as needs arise. After two years there are 70 peerings, two of them create unexpected paths between production and test. Use the hub and record any direct peering.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how two high-traffic networks in the same region should connect.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Through the transit hub | Traffic is moderate or needs inspection | Central control; hub charges |
> | Direct peering, recorded and reviewed | Very high traffic between two trusted networks | Lower cost and latency; an exception to manage |
> | Merge into one network | Components belong to one solution | Simplest; larger blast radius |

<a id="sec-private-endpoints"></a>

## 11.2 Private Endpoints and Private Service Access

Managed services have public endpoints by default. This section describes how to reach them privately. <a href="#fig-11-2">Figure 11.2</a> shows the private endpoint, private DNS and disabled public access of a managed service.



<a id="fig-11-2"></a>

![Private access to a managed service: endpoint in the solution’s subnet, private DNS, public access disabled](../../assets/diagrams/rendered/ch11-private.png)

*Figure 11.2: Private access to a managed service: endpoint in the solution’s subnet, private DNS, public access disabled*



<a id="sec_11_2_1"></a>

### 11.2.1 Private Endpoints

**Definition.** A <span data-term="private-endpoint">private endpoint</span> is a network interface with a private address in a customer’s network that connects to a managed service.

**Purpose.** It lets workloads reach managed services without the internet.

**What it includes.** An interface in a subnet of the solution’s network. A private address for the service. Policies on the service that reject public access. Support per service and region. Charges per endpoint and per gigabyte.

**Why it is needed.** Private endpoints are the main tool for “private by default”. Each one needs an address, a DNS record and a policy that disables public access, or the private path is decorative.

<a id="sec_11_2_2"></a>

### 11.2.2 Private DNS for Endpoints

**Definition.** Private DNS for endpoints is the set of zones and records that resolve a service’s public name to its private address inside the enterprise.

**Purpose.** It lets applications use standard service names while traffic stays private.

**What it includes.** Private DNS zones for service domains. Records for each endpoint. Zones linked to every network and resolver that needs them. Forwarding from colocation and sites (<a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a>). Tests that names resolve to private addresses from every place.

**Why it is needed.** DNS is where private endpoints most often fail. A zone linked in one region but not another sends the other region to the public address.

<a id="sec_11_2_3"></a>

### 11.2.3 Shared and Dedicated Endpoints

**Definition.** Shared and dedicated endpoints describe whether one endpoint serves many solutions from the hub or each solution has its own.

**Purpose.** It balances cost and administration against isolation.

**What it includes.** Shared endpoints in the hub for widely used services, such as key management or a model gateway. Dedicated endpoints in a solution’s network for its own databases and storage. Policies that limit which networks can use shared endpoints.

**Why it is needed.** Shared endpoints reduce cost and DNS work. Dedicated endpoints give clearer ownership and limit what a compromised spoke can reach.

<a id="sec_11_2_4"></a>

### 11.2.4 Service Endpoint Policies

**Definition.** Service endpoint policies are rules on a private endpoint or service that limit which resources can be reached through it.

**Purpose.** They prevent private endpoints from becoming exfiltration paths.

**What it includes.** Policies that allow only the enterprise’s own storage accounts or buckets. Rules that deny access to other customers’ resources through the same endpoint. Identity policies on the service. Logs of access.

**Why it is needed.** Without such policies, a private endpoint to object storage can reach any customer’s bucket. An attacker could copy data to their own bucket over the private path.

<a id="sec_11_2_5"></a>

### 11.2.5 Exposing Services Privately to Others

**Definition.** Exposing services privately to others means offering a solution’s own service to other networks or partners through private connectivity.

**Purpose.** It gives partners and other accounts access without public endpoints.

**What it includes.** Provider services that publish a load balancer as a private endpoint in consumers’ networks. Approval of each consumer. No address overlap concerns, because consumers see their own private address. Access logs per consumer.

**Why it is needed.** Publishing a service privately avoids peering whole networks. Consumers reach one service, not everything behind it.

**Example.** The retailer’s database, cache, storage and search services used private endpoints with public access disabled by a landing zone guardrail. Key management and the model gateway used shared endpoints in the hub.

> [!WARNING]
>
> ### Common Pitfall
>
> Private endpoint, public door open. A team adds a private endpoint to its database but leaves public access enabled. An internet scan finds the public endpoint with weak credentials. Disable public access when adding private endpoints.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where to place private endpoints for a widely used managed service.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared endpoint in the hub | Many solutions use the service | Lower cost and DNS work; wider reach from each spoke |
> | Dedicated endpoint per solution | Service holds sensitive data | Clear ownership and isolation; more endpoints and records |
> | Both, by sensitivity | Mixed use | Fit per use; two patterns to document |

*Developed as a case:* [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html).

<a id="sec-vpns"></a>

## 11.3 Site-to-Site and User VPNs

VPNs carry private traffic over public networks. This section describes their roles in solution designs. <a href="#fig-11-3">Figure 11.3</a> shows how the 14 partner links split between gateway APIs and exchange links, and the temporary tunnel they replaced.



<a id="fig-11-3"></a>

![Partner connectivity: APIs through gateways, exchange links, and a temporary site-to-site IPsec tunnel](../../assets/diagrams/rendered/ch11-vpn.png)

*Figure 11.3: Partner connectivity: APIs through gateways, exchange links, and a temporary site-to-site IPsec tunnel*



<a id="sec_11_3_1"></a>

### 11.3.1 Site-to-Site VPNs

**Definition.** A site-to-site VPN is an encrypted tunnel, usually IPsec, that connects two networks over the internet.

**Purpose.** It gives private connectivity quickly and cheaply where dedicated links are not justified.

**What it includes.** Tunnels between a cloud gateway and a site, partner or other cloud. Two tunnels for redundancy. Routing by BGP or static routes. Bandwidth limited per tunnel. Latency and variation of the internet.

**Why it is needed.** Site-to-site VPNs suit small sites, partners with modest traffic and temporary links. They also serve as backup paths for dedicated links.

<a id="sec_11_3_2"></a>

### 11.3.2 VPNs as Backup Paths

**Definition.** VPNs as backup paths are tunnels that carry traffic when a dedicated link fails.

**Purpose.** They give a cheap second path for links that need one.

**What it includes.** Tunnels that remain established but carry little traffic. Routing preferences that favour the dedicated link. Capacity, usually less than the dedicated link. Tests of failover to the tunnel.

**Why it is needed.** A backup VPN rarely carries the full load of a dedicated link. Design which traffic must flow during the failover and size the tunnel for it.

<a id="sec_11_3_3"></a>

### 11.3.3 User VPNs

**Definition.** A user VPN connects a person’s device to the enterprise network through an encrypted tunnel.

**Purpose.** It gives remote users network-level access to internal resources.

**What it includes.** Clients on devices. Concentrators in the hub or colocation. Authentication with strong methods. Access to networks rather than to individual applications. Capacity planned for peak remote work.

**Why it is needed.** User VPNs give broad network access once connected. That breadth is their main weakness, and the reason many enterprises replace them with zero trust access.

<a id="sec_11_3_4"></a>

### 11.3.4 Partner Connectivity

**Definition.** Partner connectivity is the set of paths by which suppliers, carriers and other partners reach the enterprise’s solutions.

**Purpose.** It gives partners what they need without opening the network.

**What it includes.** APIs through gateways as the default. Private service exposure for partners with private connectivity. Site-to-site VPNs for partners that need network paths. Links through exchanges for large partners. Contracts that define each partner’s access.

**Why it is needed.** Each network-level partner link is a door into the enterprise. APIs limit partners to what they need; network links give them more than that.

<a id="sec_11_3_5"></a>

### 11.3.5 Managing Tunnels

**Definition.** Managing tunnels is the operation of VPNs over their life: keys, monitoring, capacity and retirement.

**Purpose.** It keeps tunnels secure and their purpose known.

**What it includes.** Key and certificate rotation. Monitoring of tunnel state and throughput. Owners and expiry dates for each tunnel. Removal of tunnels when partners or sites change. Configuration in code (the *Infrastructure Engineering Handbook*).

**Why it is needed.** Tunnels outlive their purpose. A yearly review often finds tunnels to partners who left years ago.

**Example.** The retailer moved five of its 14 partner links to APIs and nine to exchange links. The *Enterprise Cloud Strategy Handbook*, <a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a> (Connecting Sites and Clouds), describes the move. A temporary tunnel carried the payment processor’s traffic until its exchange link was ready.

> [!WARNING]
>
> ### Common Pitfall
>
> The forgotten tunnel. A VPN to a former logistics partner stays up for three years. A vulnerability in the partner’s old router gives an attacker a path into a production network. Give every tunnel an owner and an expiry date.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a partner should reach a solution.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | APIs through the gateway | The partner needs functions, not networks | Narrow access; partner integration work |
> | Private service exposure | The partner has private connectivity to the same provider | Private path to one service; provider-specific |
> | Site-to-site VPN | The partner needs network-level access | Broad access; needs strict controls and expiry |

<a id="sec-zero-trust-network-access"></a>

## 11.4 Zero Trust Network Access

Zero trust network access gives people access to applications rather than networks. This section describes how solutions use it. <a href="#fig-11-4">Figure 11.4</a> shows identity, device and policy deciding access per application.



<a id="fig-11-4"></a>

![Zero trust network access: identity, device and policy decide access per application](../../assets/diagrams/rendered/ch11-ztna.png)

*Figure 11.4: Zero trust network access: identity, device and policy decide access per application*



<a id="sec_11_4_1"></a>

### 11.4.1 Principles of Zero Trust Access

**Definition.** <span data-term="zero-trust-network-access">Zero trust network access</span> grants a user access to specific applications after checking identity, device and context, without placing the user on the network.

**Purpose.** It limits each user to the applications they need.

**What it includes.** Verification of identity with strong authentication. Checks of device health. Policies per application and user group. Continuous evaluation during sessions. Connectors near applications that make outbound connections only. The model follows <span data-source="nist-sp-800-207">NIST SP 800-207</span>.

**Why it is needed.** Zero trust access hides applications from users who should not see them. An attacker with one user’s credentials reaches that user’s applications, not the network.

<a id="sec_11_4_2"></a>

### 11.4.2 Publishing Applications

**Definition.** Publishing applications is making a solution’s internal applications available through the access service.

**Purpose.** It lets solutions offer remote access without VPNs or public endpoints.

**What it includes.** Connectors in the solution’s network or the hub. Application definitions with names and ports. Policies by group. Logs of access per user and application. No inbound firewall openings.

**Why it is needed.** Solutions publish applications rather than ask for network access for users. The design states which applications are published and to whom.

<a id="sec_11_4_3"></a>

### 11.4.3 Administrative Access

**Definition.** Administrative access is the way administrators reach systems to manage them.

**Purpose.** It protects the most powerful access paths.

**What it includes.** Privileged access management with just-in-time elevation. Session recording. Access through the zero trust service or a bastion service, not a general VPN. Break-glass paths for emergencies. The *Security Architecture Handbook*, [Chapter 7](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance) (Authorization and Access Governance), covers privileged access.

**Why it is needed.** Administrators on a general VPN have broad network reach and broad privileges at once. Separating the network path from privilege elevation limits both.

<a id="sec_11_4_4"></a>

### 11.4.4 Zero Trust for Workloads

**Definition.** Zero trust for workloads applies the same principles to service-to-service traffic: verify identity, authorize per request, assume the network is hostile.

**Purpose.** It extends zero trust beyond user access.

**What it includes.** Workload identities and mutual TLS. Authorization policies per service. Service mesh or gateways that enforce policies (<a href="ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a>). Network policies as an extra layer.

**Why it is needed.** User zero trust and workload zero trust use different tools. Both rely on identity rather than network location.

<a id="sec_11_4_5"></a>

### 11.4.5 Moving from VPN to Zero Trust Access

**Definition.** Moving from VPN to zero trust access is the transition of users and applications from network VPNs to per-application access.

**Purpose.** It reduces broad network access step by step.

**What it includes.** Inventory of applications used over the VPN. Publication of the most used applications first. Groups of users moved in waves. A small VPN kept for exceptions with an end date. Measurement of remaining VPN use.

**Why it is needed.** Some applications do not fit zero trust access easily, such as those using odd protocols. Keep a small, time-boxed VPN for them rather than delaying everyone.

<a id="tbl-11-1"></a>



Table 11.1: Market examples of zero trust access services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Zero trust access services | <span data-product="cloudflare-one">Cloudflare One</span>, <span data-product="netskope-one">Netskope One</span>, <span data-product="prisma-sase">Prisma SASE</span>, <span data-product="zscaler-zero-trust-exchange">Zscaler Zero Trust Exchange</span> | Points of presence, device checks, protocol support and bundling with other security services differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer moved about 2,100 remote users to zero trust access during its hub migration. A VPN for 40 administrators remained until month 28, when privileged access management replaced it.

> [!WARNING]
>
> ### Common Pitfall
>
> Zero trust in name. A team publishes its application through the access service but gives every employee access. The policy is the old VPN with a new client. Write policies per application and group.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how remote administrators reach production systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Privileged access management with just-in-time elevation | Most enterprises | Strong control and audit; setup effort |
> | Zero trust access to a bastion service | Interim step | Narrower than VPN; bastion to maintain |
> | User VPN with strong authentication | Legacy systems only, time-boxed | Familiar; broad network reach |

<a id="sec-dedicated-links"></a>

## 11.5 Dedicated Links in Solution Designs

Dedicated links carry heavy or critical traffic between sites and clouds. This section describes how solutions depend on them. <a href="#fig-11-5">Figure 11.5</a> shows two locations and two paths with known capacity and failover.



<a id="fig-11-5"></a>

![Dedicated links in a solution: two locations, two paths, known capacity and failover](../../assets/diagrams/rendered/ch11-links.png)

*Figure 11.5: Dedicated links in a solution: two locations, two paths, known capacity and failover*



<a id="sec_11_5_1"></a>

### 11.5.1 When Solutions Need Dedicated Links

**Definition.** When solutions need dedicated links is the set of conditions under which a solution’s traffic should use private circuits rather than the internet.

**Purpose.** It ties link costs to real solution needs.

**What it includes.** High, steady volumes between cloud and colocation or sites. Latency or jitter requirements. Recovery traffic that must flow at known speed. Regulatory or contractual demands for private paths.

**Why it is needed.** Most solutions use the enterprise’s dedicated links rather than their own. A solution needs its own only when its traffic changes the capacity plan.

<a id="sec_11_5_2"></a>

### 11.5.2 Path Diversity

**Definition.** Path diversity means traffic has at least two independent paths, through separate locations, devices and carriers.

**Purpose.** It keeps a single failure from cutting the solution off.

**What it includes.** Two provider locations. Two colocation hubs. Separate devices and, where possible, separate carriers. Routing that uses both paths and fails over automatically. Tests that cut one path at a time.

**Why it is needed.** Two links in the same building share its risks. Diversity is only real if the paths share no single point of failure.

<a id="sec_11_5_3"></a>

### 11.5.3 Capacity and Failover

**Definition.** Capacity and failover describe how much traffic each path can carry and what happens when one fails.

**Purpose.** It makes sure the remaining paths can carry critical traffic.

**What it includes.** Normal load per path. Load when one path fails, which must fit in the survivors. Priorities for critical traffic during reduced capacity. Monitoring of utilization against thresholds.

**Why it is needed.** Four links at 60 % each cannot lose one without congestion. Size links so that the survivors carry the load.

<a id="sec_11_5_4"></a>

### 11.5.4 Encryption on Dedicated Links

**Definition.** Encryption on dedicated links protects traffic on private circuits that are not encrypted by default.

**Purpose.** It removes reliance on the privacy of a carrier’s network.

**What it includes.** Link-layer encryption where supported. IPsec over the interconnect. Application-level TLS in all cases. Key management for link encryption.

**Why it is needed.** Private does not mean encrypted. The retailer’s strategy required encryption on all WAN links, including private circuits (the *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture)).

<a id="sec_11_5_5"></a>

### 11.5.5 Solution Dependencies on Links

**Definition.** Solution dependencies on links are the records of which solutions depend on which dedicated links and with what traffic.

**Purpose.** It shows the impact of a link failure or change.

**What it includes.** A list of solutions per link. Traffic volumes and peaks. Behaviour when the link fails. Contacts for each solution. Updates when solutions move.

**Why it is needed.** When a link fails, the network team must know which solutions suffer. Without records, the first sign is a flood of incident tickets.

**Example.** From month 24, each of the retailer’s colocation hubs had two 10 Gbit/s interconnects to two provider locations, encrypted at the network layer. Warehouse systems in colocation reached the order platform over these paths.

> [!WARNING]
>
> ### Common Pitfall
>
> Two links, one building. A solution’s two interconnects terminate in the same provider location. A power failure there cuts both, and warehouse picking stops for four hours. Use separate locations.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a solution’s critical traffic between cloud and colocation is protected against link failure.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Two diverse dedicated links | Critical, high-volume traffic | Strong continuity; cost of the second link |
> | Dedicated link plus VPN backup | Moderate criticality | Cheaper; reduced capacity during failover |
> | Single dedicated link | Non-critical traffic | Cheapest; outage when the link fails |

<a id="sec-private-model-endpoints"></a>

## 11.6 Worked Example — Private Access to Model Endpoints

**Context and constraints.** At the end of year 2 the retailer’s model gateway ran in the AI platform account in both EU regions (<a href="ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a>). It called models in the primary provider’s catalogue and one external developer’s enterprise service. The contact centre assistant handled personal data, so model traffic had to stay private where possible. The December quota event of year 2 had added a fallback route to the same model in the second region. The *Enterprise Cloud Strategy Handbook*, <a href="ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a> (AI and Accelerated Infrastructure Strategy), describes the event. Its first test followed in the next quarter.

**Approach.** The architect designed private access per model source and reviewed DNS for both regions.

<a id="tbl-11-2"></a>



Table 11.2: The retailer’s private paths to model providers

| Path | Design | DNS |
|:---|:---|:---|
| Gateway to primary provider’s models | Private endpoint in each region’s AI platform network; public access off | Private zone for the model service domain |
| Gateway to external developer’s service | Private connectivity offered by the developer through the primary provider; egress allow-list as fallback | Private zone for the developer’s domain |
| Applications to gateway | Shared private endpoint in each hub | Private zone for the gateway name |
| Agents to gateway | Same shared endpoint, separate policy | Same zone |



**Decisions.** Both model sources used private paths. The gateway’s fallback route pointed to the private endpoint in the second region. <a href="#fig-11-6">Figure 11.6</a> shows the private paths to model endpoints and the DNS gap found in the fallback test.



<a id="fig-11-6"></a>

![Private paths to model endpoints. Dashed arrows: the DNS gap found in the fallback test and its fix](../../assets/diagrams/rendered/ch11-models.png)

*Figure 11.6: Private paths to model endpoints. Dashed arrows: the DNS gap found in the fallback test and its fix*



**Failure scenario.** In the first fallback test, the gateway in the second region could not reach its models. The private DNS zone for the model service was linked only to the first region’s resolvers. In the second region the name resolved to the public address, where public access was disabled, and every call failed.

**Outcome.** The zone was linked to resolvers in both regions, and DNS resolution checks from each region joined every failover drill. The second test switched model traffic to the second region in under a minute.

> [!NOTE]
>
> ### Review Checklist — Connectivity Patterns
>
> - □ Spokes connect through the hub; direct peerings are recorded exceptions.
> - □ Managed services are reached by private endpoints with public access disabled.
> - □ Private DNS zones are linked in every region and network that needs them.
> - □ Endpoint policies prevent access to resources outside the enterprise.
> - □ Partners reach functions through APIs unless network access is justified and time-boxed.
> - □ Users reach applications through zero trust access with per-application policies.
> - □ Administrators use privileged access management rather than a general VPN.
> - □ Dedicated links have diverse paths, encryption, and capacity for one path failing.

*Developed as a case:* [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html).

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- Transit through hubs scales connectivity with central control; peering suits a few high-traffic pairs.
- Private endpoints make services private only with public access disabled and DNS correct in every region.
- VPNs suit small sites, partners and backup paths; every tunnel needs an owner and an expiry date.
- Zero trust access replaces broad network access with per-application policies for users and administrators.
- Dedicated links need diverse paths, encryption and capacity that survives one failure.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  Which of your managed services still accept public connections?
2.  In which regions are your private DNS zones linked, and have you tested resolution from each?
3.  How many VPN tunnels do you have, and who owns each?
4.  Which applications still require remote users to join the network?
5.  Which solutions would stop if one of your dedicated links failed?

<a id="sec_11_8"></a>

## 11.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): connectivity in solution designs.
- *Security Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch10-zero-trust-architecture.md#sec-zero-trust-architecture) (Zero Trust Architecture in Depth): zero trust principles and architecture.
- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): network segmentation and controls.
- <span data-source="nist-sp-800-207">NIST SP 800-207</span>: zero trust architecture.

---

← [10. Virtual and Data Centre Network Design](ch10-virtual-and-data-centre-network-design.md) · [Contents](../../README.md) · [12. Load Balancing and Traffic Management](ch12-load-balancing.md) →
