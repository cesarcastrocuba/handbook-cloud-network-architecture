← [9. Hybrid and Edge Solutions](ch09-hybrid-and-edge-solutions.md) · [Contents](../../README.md) · [11. Connectivity Patterns](ch11-connectivity-patterns.md) →

<a id="sec-virtual-and-dc-networks"></a>

# 10. Virtual and Data Centre Network Design

Every solution sits on a network: virtual networks in cloud accounts, fabrics in data centres and colocation, and the links between them. A network designed for one project tends to collide with the next. This chapter describes virtual networks and subnets, hub-and-spoke designs and shared network services. It explains how solutions use the landing zone network and how to plan their addresses. It also covers data centre fabrics built with spine-leaf, EVPN and VXLAN. It closes with a network for the retailer’s order platform in two regions.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution needs networks in several accounts and regions.
> - Teams create virtual networks with overlapping ranges.
> - A cluster runs out of addresses during a scale-out.
> - Shared services such as DNS and firewalls are rebuilt in every account.
> - Colocation racks need a network that can grow and be automated.

> [!TIP]
>
> ### Key Takeaway
>
> Solution networks build on the landing zone: spokes connect to regional hubs and draw ranges from the enterprise address plan. Subnets follow tiers and zones, sized for growth and for platforms that consume many addresses. Shared services live in hubs, not in every spoke. Data centre and colocation fabrics use spine-leaf with EVPN and VXLAN so that they scale and can be managed as code.

<a id="sec-virtual-networks-and-subnets"></a>

## 10.1 Virtual Networks and Subnets

A virtual network is a private network inside a cloud account. This section describes how to structure it. <a href="#fig-10-1">Figure 10.1</a> splits a virtual network into subnets by tier and zone.



<a id="fig-10-1"></a>

![A virtual network split into subnets by tier and zone, with routes and controls](../../assets/diagrams/rendered/ch10-vnet.png)

*Figure 10.1: A virtual network split into subnets by tier and zone, with routes and controls*



<a id="sec_10_1_1"></a>

### 10.1.1 Virtual Networks

**Definition.** A virtual network is an isolated private network in a cloud account, defined by an address range, in which resources communicate.

**Purpose.** It gives a solution its own network boundary in the cloud.

**What it includes.** An address range from the enterprise plan. Subnets for different tiers. Route tables. Security groups or network security rules. Gateways and endpoints for traffic leaving the network. Scope: regional at most providers, global at some.

**Why it is needed.** The virtual network is the basic building block of cloud networking. Its range cannot easily change later, so it must be planned with growth in mind.

<a id="sec_10_1_2"></a>

### 10.1.2 Subnets by Tier and Zone

**Definition.** Subnets by tier and zone divide a virtual network into ranges for each tier, such as entry, application and data, in each availability zone.

**Purpose.** It makes routing and controls follow the solution’s structure.

**What it includes.** Entry subnets for load balancers and gateways. Application subnets for compute nodes. Data subnets for databases and private endpoints. One subnet per tier per zone where the provider’s subnets are zonal. Reserved space for future tiers.

**Why it is needed.** Subnets by tier make security rules simple: data subnets accept traffic only from application subnets. Too many tiny subnets waste addresses and complicate operations.

<a id="sec_10_1_3"></a>

### 10.1.3 Security Rules

**Definition.** Security rules are the filters, usually stateful, that allow or deny traffic to resources and subnets inside a virtual network.

**Purpose.** They enforce which tiers and services can talk.

**What it includes.** Rules by subnet, by resource group or by tag. Default deny for inbound traffic. Rules referencing groups rather than addresses. Logs of allowed and denied flows. Rules managed as code. The *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture), covers network security design.

**Why it is needed.** Rules written with addresses break when resources move. Rules written with groups or tags follow the resources.

<a id="sec_10_1_4"></a>

### 10.1.4 Routing inside the Cloud

**Definition.** Routing inside the cloud is how traffic finds its path between subnets, networks, gateways and on-premises sites.

**Purpose.** It decides which paths traffic takes and through which controls.

**What it includes.** System routes between subnets. Route tables that send traffic to firewalls or hubs. Routes learned from interconnects and VPNs. Default routes to the internet or to a central egress point. Route limits per table.

**Why it is needed.** A wrong route can bypass a firewall or send traffic to the internet. Route tables need the same review and testing as security rules.

<a id="sec_10_1_5"></a>

### 10.1.5 Addresses Consumed by Platforms

**Definition.** Addresses consumed by platforms are the private addresses used by managed services and clusters beyond the obvious virtual machines.

**Purpose.** They stop platforms from exhausting subnets unexpectedly.

**What it includes.** Kubernetes nodes and, in some network modes, every pod. Load balancers and their instances. Private endpoints to managed services. Serverless services integrated with the network. Addresses reserved by the provider in each subnet.

**Why it is needed.** Kubernetes pods can consume addresses by the thousand. Plan pod addressing explicitly, using secondary ranges or overlays (<a href="ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">Chapter 6</a>).

**Example.** Each retailer production account had one virtual network per region with entry, application and data subnets in three zones. Security rules referenced groups, not addresses, and were deployed from code.

> [!WARNING]
>
> ### Common Pitfall
>
> The subnet sized for today. A team gives its cluster a /24 subnet for nodes and pods. At the first seasonal scale-out it runs out of addresses and cannot add nodes. Size subnets for platforms that consume many addresses.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how Kubernetes pods get addresses in a cloud network.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Routable addresses from the virtual network | Pods must be reached directly from other networks | Simple routing; consumes many addresses |
> | Non-routed secondary or overlay ranges | Most clusters | Saves routable space; needs gateways for inbound paths |
> | IPv6 for pods | Platform and services support IPv6 | Abundant addresses; dual-stack work for older clients |

<a id="sec-hub-and-spoke"></a>

## 10.2 Hub and Spoke and Shared Network Services

Many accounts need common connectivity and controls. This section describes the hub-and-spoke model and the services that belong in hubs. <a href="#fig-10-2">Figure 10.2</a> connects the spokes of each account to a regional hub with shared services.



<a id="fig-10-2"></a>

![Hub and spoke: spokes per account connect to a regional hub with shared services](../../assets/diagrams/rendered/ch10-hub.png)

*Figure 10.2: Hub and spoke: spokes per account connect to a regional hub with shared services*



<a id="sec_10_2_1"></a>

### 10.2.1 The Hub-and-Spoke Model

**Definition.** The <span data-term="hub-and-spoke">hub and spoke</span> model connects many spoke networks, one per account or solution, to a central hub that provides transit and shared services.

**Purpose.** It gives every spoke the same connectivity and controls without full meshes.

**What it includes.** One hub per region. Spokes attached through a transit service or peering. Routing between spokes through the hub, when allowed. Links from the hub to on-premises and other clouds. Central inspection of traffic between zones of trust.

**Why it is needed.** Hub-and-spoke scales to hundreds of accounts. It concentrates risk in the hub, which must be highly available and carefully changed.

<a id="sec_10_2_2"></a>

### 10.2.2 Transit Services

**Definition.** Transit services are the provider components that route traffic between many virtual networks and on-premises links.

**Purpose.** They replace dozens of peerings with one routing point. Peering alone is not transitive, so a hub needs a transit service or a routing appliance.

**What it includes.** Provider transit gateways or virtual WAN hubs. Route tables that separate environments, such as production and non-production. Attachments for spokes, VPNs and interconnects. Limits on attachments and routes. Charges per attachment and per gigabyte.

**Why it is needed.** Transit services make segmentation by route table possible. Production spokes can reach shared services without reaching non-production spokes.

<a id="sec_10_2_3"></a>

### 10.2.3 Shared Network Services

**Definition.** Shared network services are network functions used by many solutions and run once in the hub.

**Purpose.** They avoid rebuilding the same services in every account.

**What it includes.** DNS resolvers and forwarding (<a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a>). Central firewalls for traffic between zones and to the internet. Internet egress with filtering. Private endpoints to shared managed services. VPN and interconnect termination. Network monitoring.

**Why it is needed.** Shared services save effort and cost. They also become dependencies that every solution must include in its resilience view.

<a id="sec_10_2_4"></a>

### 10.2.4 Central and Distributed Inspection

**Definition.** Central and distributed inspection describe where traffic is filtered: in hub firewalls or at each workload.

**Purpose.** It balances control, cost and latency.

**What it includes.** Central firewalls in the hub for traffic between trust zones and to the internet. Security rules and network policies at workloads for traffic within a zone. Service mesh policies for service-to-service traffic (<a href="ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a>). Costs of sending traffic through central firewalls.

**Why it is needed.** Sending all traffic through central firewalls adds cost and latency. Inspect centrally where zones meet and enforce locally within zones.

<a id="sec_10_2_5"></a>

### 10.2.5 Connecting Regional Hubs

**Definition.** Inter-region connectivity is the design of the paths between the hubs of two or more regions.

**Purpose.** It carries replication and failover traffic, which must work when one region is failing.

**What it includes.** Peering between regional transit services, or a provider’s global network backbone. Route tables that keep environments apart across regions. Bandwidth for database replication and backup copies. Charges per gigabyte between regions. A test of the path during failover exercises.

**Why it is needed.** Peering is not transitive, so spokes in one region do not reach the other region through it. The path needs its own design, routes and tests.

**Example.** The order platform’s database replica in the second region was fed over the peering between the two transit hubs. Replication used about 40 Mbit/s at peak, well below the link limits.

<a id="sec_10_2_6"></a>

### 10.2.6 Hub Resilience

**Definition.** Hub resilience is the design that keeps hub services available through failures and changes.

**Purpose.** It protects every solution that depends on the hub.

**What it includes.** Redundant firewall instances across zones. Two interconnects from separate locations. Hub changes through staged pipelines and maintenance windows. A hub in each region, with independent failure. Tests of hub failover.

**Why it is needed.** A hub change that breaks routing breaks every spoke. Hub changes need the most careful testing in the estate.

**Example.** In year 1, the retailer’s 42 accounts each connected to the regional transit hub of the primary provider. Production and non-production used separate route tables, and central firewalls inspected traffic to colocation and the internet.

> [!WARNING]
>
> ### Common Pitfall
>
> Every account its own firewall. Each team deploys firewall appliances in its account. Licences multiply, rules differ and nobody sees all traffic. Put shared inspection in the hub.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where traffic between spokes is inspected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central firewall in the hub | Spokes in different trust zones | Visibility and control; cost and latency |
> | Security rules at the spokes only | Spokes in the same trust zone | Cheap and fast; less central visibility |
> | Both, by zone | Mixed trust levels | Fit per path; more design work |

<a id="sec-landing-zone-network"></a>

## 10.3 Using the Landing Zone Network

Solutions in a landing zone receive a network rather than design one from scratch. This section describes what solutions receive and what they decide. <a href="#fig-10-3">Figure 10.3</a> separates what a spoke receives from what the solution decides.



<a id="fig-10-3"></a>

![The landing zone network: what a spoke receives and what the solution decides](../../assets/diagrams/rendered/ch10-lznet.png)

*Figure 10.3: The landing zone network: what a spoke receives and what the solution decides*



<a id="sec_10_3_1"></a>

### 10.3.1 What a Spoke Receives

**Definition.** What a spoke receives is the network that the landing zone creates with each account.

**Purpose.** It gives solutions a connected, compliant network on day one.

**What it includes.** A virtual network with a range from the enterprise plan. Attachment to the regional hub. DNS settings that resolve private and on-premises names. Default routes to central egress. Guardrails on public addresses and peering. Flow logs to the central log archive.

**Why it is needed.** Solutions that use the spoke as given inherit connectivity and controls that took the platform team months to build. Work against it only with a clear reason.

<a id="sec_10_3_2"></a>

### 10.3.2 What the Solution Decides

**Definition.** What the solution decides is the part of the network design that belongs to the solution team.

**Purpose.** It defines the solution’s internal network within the spoke.

**What it includes.** Subnets within the assigned range. Security rules between tiers. Private endpoints to the managed services it uses. Load balancers and their placement. Additional ranges for pods, when needed. Requests for extra links or public entry points.

**Why it is needed.** The solution decides structure inside the spoke, not connectivity outside it. Paths to other accounts, sites and the internet go through the hub.

<a id="sec_10_3_3"></a>

### 10.3.3 Public Entry Points

**Definition.** Public entry points are the places where internet traffic enters a solution.

**Purpose.** They are the most exposed parts of the network and need explicit approval.

**What it includes.** Entry through the enterprise’s content delivery and web protection service (<a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a>). Public load balancers only in approved entry subnets. No public addresses on compute. Guardrails that detect other public endpoints. A record of every entry point.

**Why it is needed.** Each public entry point is a target. A short, known list of entry points, all behind web protection, is far easier to defend.

<a id="sec_10_3_4"></a>

### 10.3.4 Private Access to Managed Services

**Definition.** Private access to managed services connects solutions to provider services over private addresses rather than public endpoints.

**Purpose.** It keeps service traffic off the internet and lets public endpoints be disabled.

**What it includes.** Private endpoints in the solution’s data subnets. Private DNS names that resolve to them. Policies on the service that reject public access. Shared endpoints in the hub for widely used services. <a href="ch11-connectivity-patterns.md#sec-connectivity-patterns">Chapter 11</a> covers private access in depth.

**Why it is needed.** Private endpoints also consume addresses and DNS records. Plan them with the subnets, not after.

<a id="sec_10_3_5"></a>

### 10.3.5 Network Changes through the Platform

**Definition.** Network changes through the platform are requests to the platform team for changes outside the spoke, such as new routes or links.

**Purpose.** They keep the shared network coherent.

**What it includes.** Requests through the platform’s process or code. Review for routing and security effects. Standard changes for common requests. Lead times for interconnect or firewall changes.

**Why it is needed.** Network changes outside the spoke affect others. A clear request path keeps them safe without blocking solutions for weeks.

**Example.** The order platform’s production spoke received a /20 range in each region, attachment to the hub, private DNS and flow logs. The solution team designed its subnets, security rules and private endpoints within that range.

> [!WARNING]
>
> ### Common Pitfall
>
> The private peering. A team peers its spoke directly with a partner’s network to save a hub change. The peering bypasses the central firewall and creates an overlapping route. Route all external links through the hub.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a solution gets a public entry point.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Through the enterprise’s delivery and protection service | Web and API traffic | Protected and consistent; dependency on the shared service |
> | Public load balancer in an approved subnet | Protocols the shared service cannot carry | Direct; needs its own protection |
> | No public entry; access through private links | Partner or internal users only | Least exposure; needs private connectivity |

<a id="sec-data-centre-fabrics"></a>

## 10.4 Data Centre Fabrics: Spine-Leaf, EVPN and VXLAN

Networks in data centres and colocation use fabrics that scale out and can be automated. This section describes their design. <a href="#fig-10-4">Figure 10.4</a> shows the spine-leaf fabric with EVPN and VXLAN overlays.



<a id="fig-10-4"></a>

![A spine-leaf fabric with an EVPN control plane and VXLAN overlays](../../assets/diagrams/rendered/ch10-fabric.png)

*Figure 10.4: A spine-leaf fabric with an EVPN control plane and VXLAN overlays*



<a id="sec_10_4_1"></a>

### 10.4.1 Spine-Leaf Topology

**Definition.** <span data-term="spine-leaf">Spine-leaf</span> is a network topology in which every leaf switch connects to every spine switch, giving equal paths between any two servers.

**Purpose.** It gives predictable latency and bandwidth that scale by adding switches.

**What it includes.** Leaf switches that connect servers, storage and external links. Spine switches that connect leaves. Equal-cost paths between leaves. Growth by adding leaves for ports and spines for bandwidth. Routing between leaves rather than large layer 2 domains.

**Why it is needed.** Spine-leaf replaced older tree designs because it scales and fails gracefully. Even small colocation footprints benefit from two spines and a few leaves.

<a id="sec_10_4_2"></a>

### 10.4.2 VXLAN Overlays

**Definition.** VXLAN (<span data-source="rfc-7348">RFC 7348</span>) is an overlay that carries layer 2 segments inside IP packets across a routed fabric.

**Purpose.** It lets segments span racks without stretching layer 2 across the physical network.

**What it includes.** Segments identified by network identifiers. Tunnel endpoints on leaf switches. Many more segments than traditional VLANs allow. Separation of tenants or zones in one fabric. Encapsulation overhead that needs larger packet sizes.

**Why it is needed.** Overlays decouple segments from the physical layout. Workloads can move between racks without readdressing.

<a id="sec_10_4_3"></a>

### 10.4.3 EVPN Control Plane

**Definition.** EVPN (<span data-source="rfc-7432">RFC 7432</span>) is a control plane that uses BGP to distribute address and segment information between fabric switches.

**Purpose.** It makes overlays scale without flooding traffic to learn addresses.

**What it includes.** BGP sessions between leaves and spines. Advertisement of host addresses and segments. Routing between segments at the leaf. Multi-homing of servers to two leaves. Standards for EVPN with VXLAN as a network virtualization overlay (<span data-source="rfc-8365">RFC 8365</span>).

**Why it is needed.** EVPN with VXLAN is the common standard for modern fabrics across vendors. It lets enterprises avoid proprietary fabric protocols.

<a id="sec_10_4_4"></a>

### 10.4.4 Border and Service Leaves

**Definition.** Border and service leaves are fabric switches that connect the fabric to WAN links, cloud interconnects, firewalls and other services.

**Purpose.** They concentrate external connectivity at known points.

**What it includes.** Connections to WAN routers and SD-WAN hubs. Interconnects to cloud providers. Firewalls and load balancers attached to service leaves. Route exchange with external networks. Redundant pairs.

**Why it is needed.** Border leaves are where the fabric meets the enterprise network. In a colocation hub, they carry the most critical paths.

<a id="sec_10_4_5"></a>

### 10.4.5 Fabric Automation

**Definition.** Fabric automation is the management of fabric configuration from intent and code rather than switch-by-switch commands.

**Purpose.** It keeps fabrics consistent and changes safe.

**What it includes.** A source of truth for the fabric’s intended state (the *Enterprise Cloud Strategy Handbook*, <a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a> (Addressing, Naming and Network Standards)). Templates that generate switch configuration. Validation before deployment. Fabric managers or networks-as-code pipelines (the *Infrastructure Engineering Handbook*). Drift detection.

**Why it is needed.** Manual fabric configuration does not survive staff changes. Intent-based automation lets small teams run fabrics reliably.

<a id="tbl-10-1"></a>



Table 10.1: Market examples of data-centre fabric software (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Fabric switch operating systems | <span data-product="arista-eos">Arista EOS</span>, <span data-product="cisco-nx-os">Cisco NX-OS</span>, <span data-product="nokia-sr-linux">Nokia SR Linux</span>, <span data-product="sonic">SONiC</span> | EVPN features, automation interfaces and hardware choices differ |
| Fabric managers | <span data-product="arista-cloudvision">Arista CloudVision</span>, <span data-product="juniper-apstra">Juniper Apstra</span>, <span data-product="nokia-eda">Nokia Event-Driven Automation</span> | Intent model, multi-vendor support and licensing differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s two colocation hubs each ran a small fabric of two spines and four leaves with EVPN and VXLAN. Border leaves connected SD-WAN hubs, partner exchange links and two 10 Gbit/s interconnects to the primary provider.

> [!WARNING]
>
> ### Common Pitfall
>
> Stretched layer 2. A team stretches a VLAN between the colocation hub and the old data centre to move servers without readdressing. A loop in the old data centre takes both down. Use routed overlays, not stretched layer 2.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the network design for a small colocation footprint.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Small spine-leaf with EVPN and VXLAN | Footprint will grow or host critical links | Scales and automates well; more switches at the start |
> | Collapsed pair of switches | Very small, stable footprint | Cheapest; harder to grow |
> | Provider-managed colocation network | Little in-house network skill | Less work; less control |

<a id="sec-address-plans"></a>

## 10.5 Address Plans for Solutions

Addresses must be unique wherever networks connect. This section describes how solutions get and use their ranges. <a href="#fig-10-5">Figure 10.5</a> divides the enterprise block into solution ranges, subnets and pod ranges.



<a id="fig-10-5"></a>

![Address plans: from the enterprise block to solution ranges, subnets and pod ranges](../../assets/diagrams/rendered/ch10-plan.png)

*Figure 10.5: Address plans: from the enterprise block to solution ranges, subnets and pod ranges*



<a id="sec_10_5_1"></a>

### 10.5.1 The Enterprise Address Plan

**Definition.** The enterprise address plan is the allocation of private address space to regions, sites, clouds and environments, recorded in an address management tool.

**Purpose.** It keeps every range unique across connected networks.

**What it includes.** Private ranges defined by <span data-source="rfc-1918">RFC 1918</span>. Blocks for each cloud region, colocation hub and site group. An IP address management tool as the record. Rules for size and allocation. The *Enterprise Cloud Strategy Handbook*, <a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a> (Addressing, Naming and Network Standards), sets the plan.

**Why it is needed.** Solutions do not invent ranges. They request them from the plan, which prevents overlaps that would block future connections.

<a id="sec_10_5_2"></a>

### 10.5.2 Sizing Solution Ranges

**Definition.** Sizing solution ranges is choosing how many addresses a solution’s network needs in each region.

**Purpose.** It avoids both exhaustion and waste.

**What it includes.** Subnets per tier and zone. Growth over the design life. Addresses consumed by platforms and endpoints. Space for a second cluster or a new tier. Standard sizes, such as a /20 for large solutions and a /23 for small ones.

**Why it is needed.** Standard sizes simplify allocation and reviews. A large solution that later needs a second range can usually get one, but contiguous ranges keep routes simple.

<a id="sec_10_5_3"></a>

### 10.5.3 Non-Routed and Shared Ranges

**Definition.** Non-routed and shared ranges are address ranges used inside a platform that are not advertised to the wider network.

**Purpose.** They save scarce routable space for addresses that must be reachable.

**What it includes.** Pod and service ranges in Kubernetes clusters. Reuse of the same non-routed range in many clusters. Shared address space from <span data-source="rfc-6598">RFC 6598</span> for some uses, checked against carrier and SD-WAN ranges. Gateways or load balancers that translate at the edge of the platform.

**Why it is needed.** Non-routed ranges let every cluster use large pod ranges without exhausting the plan. Traffic into the cluster must then enter through load balancers or gateways.

<a id="sec_10_5_4"></a>

### 10.5.4 IPv6 in Solutions

**Definition.** IPv6 in solutions is the use of IPv6 addresses for solution components, alone or alongside IPv4.

**Purpose.** It removes address scarcity for platforms that need many addresses.

**What it includes.** Dual-stack entry points for customers. IPv6 inside clusters for pods. IPv4 kept where older systems require it. Address plans for IPv6 per region and account. Security rules for both families. <span data-source="rfc-8200">RFC 8200</span> specifies IPv6.

**Why it is needed.** IPv6 inside platforms avoids the pod address problem entirely. Dual-stack work at the edges remains, because many enterprise systems still use IPv4 only.

<a id="sec_10_5_5"></a>

### 10.5.5 Keeping the Plan True

**Definition.** Keeping the plan true means recording every allocation and reconciling the plan with deployed networks.

**Purpose.** It keeps the plan useful as networks change.

**What it includes.** Allocations recorded before use. Automated discovery of deployed ranges from accounts and fabrics. Reports of unrecorded or overlapping ranges. Reclaiming ranges from retired solutions.

**Why it is needed.** Plans that are not reconciled become fiction. Automated comparison with deployed networks catches the range someone took without asking.

**Example.** The retailer’s cloud block gave each large production account a /20 per region and each small account a /23. New Kubernetes clusters used IPv6 for pods from year 2 (the *Enterprise Cloud Strategy Handbook*, <a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a> (Addressing, Naming and Network Standards)).

> [!WARNING]
>
> ### Common Pitfall
>
> The default range. A team creates an account with the provider’s default range. It overlaps two store networks, and the solution cannot reach them without address translation. Request ranges from the plan.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to provide addresses for many Kubernetes pods.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Non-routed ranges reused per cluster | IPv4 platforms with many clusters | Saves routable space; inbound through gateways |
> | IPv6 for pods | Platform and services support IPv6 | Abundant and routable; dual-stack edges |
> | Large routable ranges per cluster | Few clusters with direct pod access needs | Simple; consumes the plan quickly |

<a id="sec-order-platform-network"></a>

## 10.6 Worked Example — A Network for the Order Platform in Two Regions

**Context and constraints.** In year 1 the order platform needed networks in two EU regions (Chapter 1). Each region had a transit hub of the landing zone. The data centre still held the network hub, with a single 1 Gbit/s interconnect. Two colocation hubs replaced it by month 24 (the *Enterprise Cloud Strategy Handbook*, <a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a> (Connecting Sites and Clouds)). The platform used managed Kubernetes in three zones, a managed relational database and a cache. Search still ran on a self-run cluster of virtual machines, managed from month 20 (<a href="ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a>).

**Approach.** The architect requested a /20 per region for production and designed subnets by tier and zone. The first design used routable addresses for pods, from the same /20.

<a id="tbl-10-2"></a>



Table 10.2: The retailer’s regional subnet plan

| Subnet | Size per zone | Purpose |
|:---|:---|:---|
| Entry | /26 | Regional load balancers and gateways |
| Application (nodes) | /23 | Cluster nodes |
| Data | /26 | Private endpoints to database and cache; search cluster virtual machines |
| Pods (first design) | /23 shared with nodes | Routable pod addresses |
| Pods (final design) | Non-routed /16 per cluster | Pod addresses not advertised |



**Decisions.** Entry traffic came through the enterprise’s delivery and protection service to the regional load balancers. Data subnets accepted traffic only from the application subnets. Routes to colocation and stores went through the hub’s firewalls. <a href="#fig-10-6">Figure 10.6</a> shows the order platform network and the address exhaustion found in the load test.



<a id="fig-10-6"></a>

![The order platform network in one region. Dashed arrows: address exhaustion found in the load test and its fix](../../assets/diagrams/rendered/ch10-ordernet.png)

*Figure 10.6: The order platform network in one region. Dashed arrows: address exhaustion found in the load test and its fix*



**Failure scenario.** In the peak load test, the cluster scaled to about 75 % of the planned Black Friday capacity and stopped adding pods. Routable pod addresses had exhausted the node subnets. The cluster was rebuilt with pods in a non-routed range, and inbound traffic reached them only through the load balancers.

**Outcome.** The rebuilt cluster passed the full load test with room for twice the planned peak. The order platform used about 1,400 of the 4,096 routable addresses in each region. Non-routed pod ranges became the default for all IPv4 clusters.

> [!NOTE]
>
> ### Review Checklist — Virtual and Data Centre Network Design
>
> - □ Solution ranges come from the enterprise address plan and are recorded.
> - □ Subnets follow tiers and zones and are sized for growth and platform consumption.
> - □ Pod addressing uses non-routed ranges or IPv6 unless direct reach is needed.
> - □ Spokes connect through the regional hub; external links go through the hub.
> - □ Shared network services run once in the hub and appear in resilience views.
> - □ Public entry points are few, recorded and behind web protection.
> - □ Security rules use groups or tags rather than addresses.
> - □ Data centre and colocation fabrics use spine-leaf with EVPN and VXLAN, managed from intent.

*Developed as a case:* [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html).

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- Virtual networks are structured by tier and zone; their ranges come from the enterprise plan.
- Hub-and-spoke gives every account connectivity and shared services; the hub must be resilient and carefully changed.
- Solutions use the landing zone network and decide only their internal structure.
- Spine-leaf fabrics with EVPN and VXLAN scale and automate well, even in small colocation footprints.
- Address plans must account for platforms that consume many addresses, using non-routed ranges or IPv6.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  Which of your accounts use ranges that are not in your address plan?
2.  How many addresses would your largest cluster need at peak, and does its subnet have them?
3.  Which shared network services does every solution depend on, and are they in resilience views?
4.  How many public entry points do you have, and are all behind web protection?
5.  Is your colocation network managed from intent or by hand?

<a id="sec_10_8"></a>

## 10.8 Further Reading

- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): zones, segmentation and network controls.
- <span data-source="rfc-1918">RFC 1918</span>: address allocation for private internets.
- <span data-source="rfc-7348">RFC 7348</span>: VXLAN.
- <span data-source="rfc-7432">RFC 7432</span>: BGP MPLS-based Ethernet VPN.
- <span data-source="rfc-8365">RFC 8365</span>: EVPN as a network virtualization overlay.

---

← [9. Hybrid and Edge Solutions](ch09-hybrid-and-edge-solutions.md) · [Contents](../../README.md) · [11. Connectivity Patterns](ch11-connectivity-patterns.md) →
