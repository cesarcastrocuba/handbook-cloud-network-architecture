← [8. Infrastructure for AI: Accelerators and Agent Sandboxes](ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md) · [Contents](../../README.md) · [10. Virtual and Data Centre Network Design](ch10-virtual-and-data-centre-network-design.md) →

<a id="sec-hybrid-and-edge"></a>

# 9. Hybrid and Edge Solutions

Some parts of a solution must run where the work happens: in stores, warehouses, plants or vehicles. They need local compute because networks fail, latency matters or data is too large to send. This chapter describes edge patterns and running containers and Kubernetes at the edge. It covers designing for disconnected operation, running inference at the edge and managing fleets of edge sites. It closes with the retailer’s store platform when the WAN is down. The *Enterprise Cloud Strategy Handbook*, <a href="ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a> (Edge, Stores and Workplace Infrastructure), covers the strategy and the standard kit.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A site must keep working when its network link fails.
> - Devices produce more data than the network can carry to a region.
> - A solution spans cloud services and local systems in hundreds of sites.
> - Updates to site software take weeks and break some sites.
> - Teams want to run models next to cameras or machines.

> [!TIP]
>
> ### Key Takeaway
>
> Edge solutions put the functions that must survive network loss, or need low latency, at the site, and keep everything else central. They run as a fleet of small, identical sites managed from code. Disconnected operation is designed function by function, with known limits and tested recovery. Edge inference uses small models updated through the same fleet pipeline.

<a id="sec-edge-patterns"></a>

## 9.1 Edge Patterns

Edge solutions follow a few recurring patterns. This section describes them and when each fits. <a href="#fig-9-1">Figure 9.1</a> separates what runs at the site from what stays central.



<a id="fig-9-1"></a>

![Edge patterns: what runs at the site and what stays central](../../assets/diagrams/rendered/ch09-patterns.png)

*Figure 9.1: Edge patterns: what runs at the site and what stays central*



<a id="sec_9_1_1"></a>

### 9.1.1 Local First, Central Copy

**Definition.** Local first, central copy is a pattern in which a site runs a function locally and synchronizes its data with central services.

**Purpose.** It keeps the function working when the network fails.

**What it includes.** Local services and data stores. Queues that hold events until the network returns. Central services that receive and merge site data. Rules on which copy is authoritative for each kind of data.

**Why it is needed.** This pattern suits tills, stock and anything a site cannot pause. It needs careful design of synchronization and conflicts.

<a id="sec_9_1_2"></a>

### 9.1.2 Central First, Local Cache

**Definition.** Central first, local cache is a pattern in which a function runs centrally and the site keeps a cache for reads during outages.

**Purpose.** It keeps sites able to read critical data without running full services locally.

**What it includes.** Caches of reference data, such as prices and product details. Cache refresh rules and maximum age. Read-only operation during outages. Clear signals to users when data may be stale.

**Why it is needed.** Local caches are simpler than local services. They suit data that changes centrally and is mostly read at the site.

<a id="sec_9_1_3"></a>

### 9.1.3 Filter and Forward

**Definition.** Filter and forward is a pattern in which the site processes raw data locally and sends only results or summaries centrally.

**Purpose.** It reduces network traffic and keeps raw data local.

**What it includes.** Processing of video, sensor or log data at the site. Summaries, alerts and counts sent central. Local retention of raw data for a short period. Privacy benefits when raw data stays in the site.

**Why it is needed.** Video from many cameras cannot travel to a region economically. Processing it at the site and sending counts costs far less.

<a id="sec_9_1_4"></a>

### 9.1.4 Hybrid Services across Places

**Definition.** Hybrid services across places are solutions with components in a cloud region and in colocation or sites, linked by the enterprise network.

**Purpose.** They let each component sit where it fits best.

**What it includes.** Cloud services calling site or colocation systems. Paths over the enterprise WAN and interconnects (the *Enterprise Cloud Strategy Handbook*, <a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a> (Connecting Sites and Clouds)). Latency and failure modes of those paths. Identity and logging that work in every place.

**Why it is needed.** Hybrid paths fail more often than paths inside one region. Each cross-place call needs a timeout, a retry policy and a behaviour when the other side is unreachable.

<a id="sec_9_1_5"></a>

### 9.1.5 Choosing What Runs at the Edge

**Definition.** Choosing what runs at the edge is deciding which functions of a solution must run at the site.

**Purpose.** It keeps the edge as small as possible.

**What it includes.** Functions that must work without the network. Functions with latency needs the network cannot meet. Functions with data too large to send. Everything else stays central. The autonomy test per function (the *Enterprise Cloud Strategy Handbook*, <a href="ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a> (Workload Placement Strategy)).

**Why it is needed.** Each function moved to the edge multiplies by the number of sites. Two hundred sites with one more service means two hundred more things to update and monitor.

**Example.** The retailer’s store platform ran four functions locally: till back end, stock and prices, label printing and handheld scanning. Store reporting and staff scheduling stayed in the cloud.

> [!WARNING]
>
> ### Common Pitfall
>
> Everything at the edge. A team moves a whole store application to the site to be safe. It now patches and monitors 220 copies of a service that only needed a local price cache. Move only the functions that must be local.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a site function should behave during network loss.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Run locally and synchronize later | The site cannot pause the function | Full operation; synchronization complexity |
> | Read from a local cache | Function mostly reads central data | Simpler; read-only during outages |
> | Pause and queue requests | Delay is acceptable | Simplest; function unavailable during outages |

<a id="sec-kubernetes-at-the-edge"></a>

## 9.2 Kubernetes and Containers at the Edge

Containers bring the same packaging and deployment to edge sites as to the cloud. This section describes edge runtimes and their design. <a href="#fig-9-2">Figure 9.2</a> shows small clusters per site under one fleet configuration.



<a id="fig-9-2"></a>

![Kubernetes at the edge: small clusters per site, one fleet configuration](../../assets/diagrams/rendered/ch09-edgek8s.png)

*Figure 9.2: Kubernetes at the edge: small clusters per site, one fleet configuration*



<a id="sec_9_2_1"></a>

### 9.2.1 Edge Runtimes

**Definition.** Edge runtimes are the container platforms that run on site hardware, from container engines to lightweight Kubernetes distributions.

**Purpose.** They let sites run the same images and deployment methods as central platforms.

**What it includes.** Lightweight Kubernetes distributions (<a href="ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">Chapter 6</a>). Container engines without orchestration for very small devices. Immutable operating systems built for edge nodes. Remote management agents.

**Why it is needed.** A lightweight Kubernetes distribution gives sites the same deployment model as the cloud. For single-purpose devices, a container engine may be enough.

<a id="sec_9_2_2"></a>

### 9.2.2 Single-Node and Two-Node Sites

**Definition.** Single-node and two-node sites are edge clusters with one or two physical nodes.

**Purpose.** They match edge hardware to the importance and size of the site.

**What it includes.** One node in most sites, with a recovery plan when it fails. Two nodes in large or critical sites, for continuity during a node failure. Witness services in the cloud for two-node quorum. Local storage replicated between two nodes.

**Why it is needed.** A single node is a single point of failure. That is acceptable when tills can sell without it for the time it takes to replace it; otherwise, two nodes are needed.

<a id="sec_9_2_3"></a>

### 9.2.3 Edge Workload Design

**Definition.** Edge workload design is shaping services to run on small, remote and sometimes disconnected hardware.

**Purpose.** It makes services fit the limits of the edge.

**What it includes.** Small memory and CPU footprints. Local data stores with bounded size. Tolerance of restarts and clock changes. Health checks that work without central services. Logs and metrics buffered locally.

**Why it is needed.** Services built for the cloud assume plentiful resources and constant connectivity. Edge versions need explicit limits and offline behaviour.

<a id="sec_9_2_4"></a>

### 9.2.4 Device Connections

**Definition.** Device connections are the links between edge services and local devices, such as tills, scanners, printers and cameras.

**Purpose.** They connect the edge platform to the work done in the site.

**What it includes.** Local network segments for devices (the *Security Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot) (Operational Technology, Stores and IoT)). Protocols the devices use. Drivers or gateways for older devices. Addressing by name rather than fixed addresses. Device identity and certificates.

**Why it is needed.** Devices often outlive the edge platform. Abstracting them behind local services lets the platform change without replacing devices.

<a id="sec_9_2_5"></a>

### 9.2.5 Security at the Edge

**Definition.** Security at the edge is protecting site hardware, software and data that sit outside controlled data centres.

**Purpose.** It accounts for physical access and limited supervision.

**What it includes.** Encrypted disks with keys not stored on the node. Secure boot and signed images. No local administrator accounts in normal use. Outbound-only management connections. Rapid revocation of a stolen node’s credentials.

**Why it is needed.** Edge nodes can be stolen or tampered with. Assume physical access by an attacker and design so that a stolen node reveals nothing useful.

**Example.** The retailer’s store kit ran a lightweight Kubernetes distribution on one small node per store and two nodes in the 12 largest stores. Disks were encrypted with keys released by a central service at boot.

> [!WARNING]
>
> ### Common Pitfall
>
> Fixed addresses everywhere. Store services call printers and terminals by fixed addresses. A network change in one store breaks label printing for a day. Address devices by name.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how many edge nodes a site needs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One node, with fast replacement | Site functions survive a node loss for a day | Lowest cost; outage of local functions until replacement |
> | Two nodes | Large or critical sites | Continuity through node failure; double hardware |
> | Three or more nodes | Very large sites with heavy local processing | Full cluster resilience; cost and space |

<a id="sec-disconnected-operation"></a>

## 9.3 Disconnected Operation

Edge solutions earn their place when the network fails. This section describes how to design and test operation without the network. <a href="#fig-9-3">Figure 9.3</a> shows what works offline, its limits, the queues and the recovery after reconnection.



<a id="fig-9-3"></a>

![Disconnected operation: functions, limits, queues and recovery after reconnection](../../assets/diagrams/rendered/ch09-offline.png)

*Figure 9.3: Disconnected operation: functions, limits, queues and recovery after reconnection*



<a id="sec_9_3_1"></a>

### 9.3.1 Offline Functions and Limits

**Definition.** Offline functions and limits state which functions work without the network, for how long and within which bounds.

**Purpose.** It makes disconnected operation a design target rather than a hope.

**What it includes.** The list of functions that work offline. Maximum offline time each supports. Limits such as card payment values or credit exposure. Data age limits, such as prices valid for 72 hours. Behaviour at each limit.

**Why it is needed.** “Works offline” without limits is untestable. A design that says “tills sell for 4 hours within offline card limits” can be tested and improved.

<a id="sec_9_3_2"></a>

### 9.3.2 Local Identity and Authentication

**Definition.** Local identity and authentication are the ways users and devices sign in at a site when central identity services are unreachable.

**Purpose.** It keeps staff working during outages without weakening security.

**What it includes.** Cached credentials or tokens with offline lifetimes. Local validation of signed tokens. Device certificates checked locally. Limits on what can be done with offline credentials. Revocation when the network returns.

**Why it is needed.** Identity is the most common hidden central dependency. Many edge designs fail because users cannot sign in, not because local services stop.

<a id="sec_9_3_3"></a>

### 9.3.3 Queues and Synchronization

**Definition.** Queues and synchronization hold events at the site during outages and deliver them centrally when the network returns.

**Purpose.** They ensure no transaction is lost and central systems catch up.

**What it includes.** Durable local queues sized for the maximum offline time. Ordering and idempotency so that replays do not duplicate. Bandwidth-aware catch-up that does not saturate the link. Monitoring of queue depth.

**Why it is needed.** The catch-up after a long outage can be large. Sites returning at once can overload central services; spread their catch-up.

<a id="sec_9_3_4"></a>

### 9.3.4 Conflicts and Reconciliation

**Definition.** Conflicts and reconciliation handle differences between site and central data after an outage.

**Purpose.** It restores one consistent view without manual repair.

**What it includes.** Rules per data type: site wins, central wins or merge. Stock adjustments merged as deltas rather than overwritten. Reports of conflicts that need people. Reconciliation of payments with the payment provider.

**Why it is needed.** Conflicts are inevitable when both sides change data. Designing the rules in advance avoids late-night fixes.

<a id="sec_9_3_5"></a>

### 9.3.5 Testing Disconnected Operation

**Definition.** Testing disconnected operation means cutting the network at real sites and checking that functions work within their limits.

**Purpose.** It proves offline behaviour that only real outages would otherwise test.

**What it includes.** Planned network-off tests in pilot sites. Tests longer than the design limit to see what fails first. Tests at busy times, with care. Checks of identity, printing, payment and reconciliation. Findings fed into the design.

**Why it is needed.** Lab tests miss the dependencies that only real sites have. Monthly network-off tests in a few sites find them before an outage does.

**Example.** The retailer’s stores were designed to sell for 2 hours without the network from year 1. The design was raised to 4 hours in year 3, after a regional outage. The *Enterprise Cloud Strategy Handbook*, <a href="ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a> (Infrastructure Resilience Strategy), describes it. Prices were held for 72 hours.

> [!WARNING]
>
> ### Common Pitfall
>
> Offline limits nobody set. A store loses its network for five hours. Tills keep accepting cards with no offline limit, and the payment team finds unrecoverable declined payments the next day. Set and test limits for every offline function.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how long a site function should work offline.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Longer than the longest expected outage | Function is essential to the site | Strong continuity; more local data and risk |
> | As long as business limits allow | Payment or credit exposure grows over time | Balanced risk; function stops at the limit |
> | Short, then pause | Function can wait | Simple; outage visible to users |

<a id="sec-inference-at-the-edge"></a>

## 9.4 Inference at the Edge

Some models must run at the site. This section describes when and how. <a href="#fig-9-4">Figure 9.4</a> shows models running at the site, results sent central and updates through the fleet.



<a id="fig-9-4"></a>

![Edge inference: small models at the site, results sent central, models updated through the fleet](../../assets/diagrams/rendered/ch09-inference.png)

*Figure 9.4: Edge inference: small models at the site, results sent central, models updated through the fleet*



<a id="sec_9_4_1"></a>

### 9.4.1 When to Infer at the Edge

**Definition.** When to infer at the edge is the set of conditions that justify running a model at the site rather than centrally.

**Purpose.** It keeps edge inference to cases where it pays.

**What it includes.** Raw data too large to send, such as video. Latency needs below what the network provides. Operation that must continue offline. Privacy rules that keep raw data at the site.

**Why it is needed.** Most models run better centrally, where capacity is elastic and updates are easy. Edge inference suits small, frequent tasks on local data.

<a id="sec_9_4_2"></a>

### 9.4.2 Edge Models and Hardware

**Definition.** Edge models and hardware are the small models and accelerators that run inference at sites.

**Purpose.** They match model size to the limited resources of edge nodes.

**What it includes.** Small, optimized models. Inference runtimes for edge hardware. Accelerators in edge nodes or cameras. Memory and power limits. Model formats portable across hardware.

**Why it is needed.** Edge hardware lasts years. Choose models and runtimes that can be updated without new hardware.

<a id="sec_9_4_3"></a>

### 9.4.3 Model Updates through the Fleet

**Definition.** Model updates through the fleet distribute new model versions to sites using the same rings as software updates.

**Purpose.** They keep edge models current without manual work.

**What it includes.** Models packaged as images or artefacts. Rollout rings: lab, pilot sites, regions. Checks of model quality on pilot sites. Rollback to the previous model. Version records per site.

**Why it is needed.** A bad model at every site at once is a fleet-wide incident. Rings and quality checks catch problems early.

<a id="sec_9_4_4"></a>

### 9.4.4 Privacy and Data at the Edge

**Definition.** Privacy and data at the edge are the rules for personal data processed by edge models.

**Purpose.** They keep edge inference within law and customer expectations.

**What it includes.** Processing raw images locally and deleting them quickly. Sending only counts or anonymous results. Signage and assessments where required. Access controls on any stored data.

**Why it is needed.** Edge processing can be more private than central processing, because raw data never leaves the site. The design must make that true and show it.

<a id="sec_9_4_5"></a>

### 9.4.5 Monitoring Edge Models

**Definition.** Monitoring edge models tracks their accuracy and behaviour across sites.

**Purpose.** It finds sites where models perform poorly.

**What it includes.** Sample checks against human labels. Comparisons between sites. Alerts when results fall outside expected ranges. Resource use on edge hardware.

**Why it is needed.** Lighting, camera angles and store layouts differ. A model that works in the pilot may fail in some stores; site-level monitoring finds them.

<a id="tbl-9-1"></a>



Table 9.1: Market examples of edge inference runtimes (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Edge inference runtimes | <span data-product="litert">LiteRT</span>, <span data-product="nvidia-tensorrt">NVIDIA TensorRT</span>, <span data-product="onnx-runtime">ONNX Runtime</span>, <span data-product="openvino">OpenVINO</span> | Supported hardware, model formats and optimization tools differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s queue detection ran a small model on the store kit’s accelerator in 220 stores. It sent only counts to the central platform and received monthly model updates through the fleet rings.

> [!WARNING]
>
> ### Common Pitfall
>
> The model that shipped to every store. A new queue model goes to all stores at once. In stores with glass fronts it misreads reflections, and staff are called to empty tills for a week. Roll models through rings with site checks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a vision model for sites should run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At the site, on edge accelerators | Video is large; results needed locally or offline | Little network use; edge hardware and fleet updates |
> | Centrally, with video streamed | Few sites, good networks, heavy models | Easy updates; network cost and privacy concerns |
> | Centrally on sampled frames | Results tolerate delay | Moderate network use; less timely |

<a id="sec-managing-edge-fleets"></a>

## 9.5 Managing Edge Fleets

Hundreds of sites need the discipline of a fleet. This section describes how to deploy, update and monitor them. <a href="#fig-9-5">Figure 9.5</a> shows desired state in code, rollout rings, monitoring and replacement.



<a id="fig-9-5"></a>

![Managing an edge fleet: desired state in code, rings, monitoring and replacement](../../assets/diagrams/rendered/ch09-fleetops.png)

*Figure 9.5: Managing an edge fleet: desired state in code, rings, monitoring and replacement*



<a id="sec_9_5_1"></a>

### 9.5.1 Desired State for Sites

**Definition.** Desired state for sites is the description, in code, of what every site should run and how it is configured.

**Purpose.** It makes sites identical and their changes reviewable.

**What it includes.** A site template with variations by site size. Workloads and versions per site group. Configuration values per site, such as addresses and store numbers. GitOps agents that pull and apply the desired state (the *Infrastructure Engineering Handbook*).

**Why it is needed.** Sites configured by hand drift within weeks. Desired state in code lets the platform team change 220 sites as easily as one.

<a id="sec_9_5_2"></a>

### 9.5.2 Zero-Touch Provisioning

**Definition.** <span data-term="zero-touch-provisioning">Zero-touch provisioning</span> is the automatic setup of a new or replaced site node when it is powered on, without on-site expertise.

**Purpose.** It lets non-technical staff install and replace edge nodes.

**What it includes.** Nodes shipped with a minimal image. Secure enrolment on first boot. Download of the site’s desired state. Validation checks before the node takes over. A courier and replacement process.

**Why it is needed.** Zero-touch provisioning turns a technician visit into a courier delivery. It depends on secure enrolment, so a stolen node cannot join the fleet.

<a id="sec_9_5_3"></a>

### 9.5.3 Rollout Rings

**Definition.** Rollout rings are groups of sites that receive changes in sequence, from a lab to pilot sites to all regions.

**Purpose.** They limit the impact of a bad change.

**What it includes.** Lab sites, pilot sites and regional groups. Health checks and wait times between rings. Automatic stop on failures. Rollback to the previous version. Faster paths for urgent security fixes.

**Why it is needed.** Rings make fleet changes safe enough to make often. Frequent small changes are safer than rare large ones.

<a id="sec_9_5_4"></a>

### 9.5.4 Fleet Monitoring

**Definition.** Fleet monitoring collects health, version and performance data from every site.

**Purpose.** It finds failing sites and outliers quickly.

**What it includes.** Health of nodes and workloads. Versions per site against desired state. Offline queue depth and synchronization status. Resource use. Alerts that group many sites to avoid floods.

**Why it is needed.** With hundreds of sites, something is always wrong somewhere. Monitoring must show patterns, such as a version failing in all stores with one printer model.

<a id="sec_9_5_5"></a>

### 9.5.5 Lifecycle of Edge Hardware

**Definition.** The lifecycle of edge hardware covers purchase, deployment, replacement and disposal of site nodes.

**Purpose.** It keeps the fleet supported and secure over years.

**What it includes.** Standard models per site size. Spare stock for replacements. Refresh cycles aligned with support dates. Secure wiping before disposal or return. Records of each node’s location and state.

**Why it is needed.** Edge hardware is spread across many sites and easily lost track of. Records and wiping rules prevent data leaks from discarded nodes.

<a id="tbl-9-2"></a>



Table 9.2: Market examples of GitOps and fleet delivery for edge clusters (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| GitOps and fleet delivery for edge clusters | <span data-product="argo-cd">Argo CD</span>, <span data-product="flux">Flux</span>, <span data-product="kubeedge">KubeEdge</span>, Rancher <span data-product="rancher-fleet">Fleet</span> | Scale of fleets, offline behaviour and device support differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s store fleet used rings of a lab, the 12 pilot stores, then the other stores in waves by country. A till update reached all stores in 2 days instead of 3 weeks before the platform.

> [!WARNING]
>
> ### Common Pitfall
>
> Desired state with local edits. A store technician changes a setting on a node to fix a printer. The GitOps agent reverts it overnight, and the printer fails again. Route all changes through the repository.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how quickly fleet changes reach all sites.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rings over days with health checks | Normal changes | Safe; changes take days |
> | Rings over hours | Urgent security fixes | Fast; less time to catch faults |
> | All sites at once | Emergency only, with rollback ready | Fastest; fleet-wide risk |

<a id="sec-store-platform-wan-down"></a>

## 9.6 Worked Example — Running the Store Platform When the WAN Is Down

**Context and constraints.** In year 2 the store platform ran in about 150 of 220 stores, and rollout continued with store refurbishments. Stores had to sell for 2 hours without the network (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>). The platform ran till back end, stock and prices, label printing and handheld scanning. Monthly WAN-off tests ran in the 12 pilot stores.

**Approach.** The edge architect extended the WAN-off test to 4 hours in three pilot stores on quiet weekday mornings. The test checked every function against its offline limit.

<a id="tbl-9-3"></a>



Table 9.3: Results of the retailer’s four-hour WAN-off test

| Function | Offline design | Result at 1 hour | Result at 4 hours |
|:---|:---|:---|:---|
| Tills and card payments | Within offline card limits | Working | Working; two payments above limits declined as designed |
| Prices | 72 hours of scheduled prices | Working | Working |
| Label printing | Local service | Working | Working |
| Handheld scanning | Local stock lookup | Working | Stopped: staff could not sign in |
| Queue of sales events | Durable local queue | Working | Working; catch-up in 9 minutes after reconnection |



**Decisions.** The handheld failure led to local validation of signed tokens and an offline lifetime of 12 hours for handheld sessions. Catch-up after reconnection was spread over random delays to avoid many stores returning at once. <a href="#fig-9-6">Figure 9.6</a> follows the store with the WAN down and the identity dependency found at 1 hour 10 minutes.



<a id="fig-9-6"></a>

![Store platform with the WAN down. Dashed arrows: the identity dependency found at 1 hour 10 minutes and its fix](../../assets/diagrams/rendered/ch09-wan.png)

*Figure 9.6: Store platform with the WAN down. Dashed arrows: the identity dependency found at 1 hour 10 minutes and its fix*



**Failure scenario.** At 1 hour 10 minutes, handheld sessions expired. The handhelds tried to renew tokens with the central identity service, failed, and logged staff out. Stock checks and shelf replenishment stopped in the three stores. Monthly tests ran 1 hour, half the 2-hour requirement, and never reached the expiry.

**Outcome.** After the fix, a second 4-hour test passed for every function. When the regional outage of year 3 left stores offline for 3 hours 20 minutes, handhelds kept working. WAN-off tests became longer than the design limit by rule.

> [!NOTE]
>
> ### Review Checklist — Hybrid and Edge Solutions
>
> - □ Only functions that must survive network loss, or need low latency, run at the edge.
> - □ Each offline function has a stated time and business limit.
> - □ Identity works offline for the functions that must continue.
> - □ Local queues are durable, sized for the maximum offline time and drained gradually.
> - □ Conflict rules exist for every kind of data changed at both ends.
> - □ Sites are configured from desired state in code, with zero-touch provisioning.
> - □ Changes, including models, roll through rings with health checks.
> - □ Network-off tests run longer than the design limit.

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- Edge solutions keep local only the functions that must survive network loss or need low latency.
- Lightweight container platforms bring cloud deployment methods to sites.
- Disconnected operation is designed function by function, with limits, local identity, queues and reconciliation.
- Edge inference suits small models on large local data, updated through fleet rings.
- Edge sites are managed as a fleet: desired state, zero-touch provisioning, rings and monitoring.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  Which of your site functions stop when the network fails, and did anyone decide that?
2.  How do your site users sign in when central identity is unreachable?
3.  How long do your network-off tests run, compared with your design limit?
4.  Which site changes still need a technician visit?
5.  Where do raw images from your site cameras go, and for how long?

<a id="sec_9_8"></a>

## 9.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): edge in solution infrastructure.
- *Security Architecture Handbook*, [Chapter 18](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch18-ot-stores-and-iot.md#sec-ot-stores-iot) (Operational Technology, Stores and IoT): securing stores and devices.
- *Data Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems) (Distributed Data Systems): synchronization and conflicts.

---

← [8. Infrastructure for AI: Accelerators and Agent Sandboxes](ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md) · [Contents](../../README.md) · [10. Virtual and Data Centre Network Design](ch10-virtual-and-data-centre-network-design.md) →
