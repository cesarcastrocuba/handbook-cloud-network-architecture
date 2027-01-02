← [5. Choosing Compute](ch05-choosing-compute.md) · [Contents](../../README.md) · [7. Storage and Stateful Workloads](ch07-storage-and-stateful-workloads.md) →

<a id="sec-kubernetes-platform"></a>

# 6. Kubernetes Platform Architecture

Kubernetes has become the common runtime for containers across clouds, data centres and edge sites. Running it well is a platform design problem: how many clusters, how teams share them, who runs the control plane and how upgrades happen. This chapter describes cluster design, multi-cluster fleets and tenancy. It compares managed services, self-managed clusters and distributions, and describes the alternatives to Kubernetes. It closes with the retailer choosing between a cluster per team and a cluster per environment.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Several teams want Kubernetes and each plans its own cluster.
> - A cluster upgrade is overdue because nobody owns it.
> - One team’s workload slows or evicts another team’s services.
> - The enterprise must choose between managed Kubernetes and a distribution it runs itself.
> - Small teams struggle with Kubernetes and ask whether they need it at all.

> [!TIP]
>
> ### Key Takeaway
>
> A Kubernetes platform is a product with users, owners and a roadmap, not a cluster that a project builds. Cluster boundaries follow failure, security and lifecycle needs; tenancy inside clusters uses namespaces, quotas and policies. Managed control planes remove much of the work; fleets need automation for configuration and upgrades. Teams that do not need Kubernetes features should not be made to carry it.

<a id="sec-cluster-design"></a>

## 6.1 Cluster Design

A cluster is the unit of failure, upgrade and security boundary in Kubernetes. This section describes the main design choices inside one cluster. <a href="#fig-6-1">Figure 6.1</a> shows the control plane, node pools across zones and platform services of a cluster.



<a id="fig-6-1"></a>

![A cluster: control plane, node pools across zones and platform services](../../assets/diagrams/rendered/ch06-cluster.png)

*Figure 6.1: A cluster: control plane, node pools across zones and platform services*



<a id="sec_6_1_1"></a>

### 6.1.1 Control Plane and Nodes

**Definition.** The control plane is the set of Kubernetes components that store cluster state and schedule workloads; nodes are the machines that run them.

**Purpose.** It separates cluster management from the capacity that runs applications.

**What it includes.** API server, state store, scheduler and controllers. Managed control planes run by the provider, or self-run ones. Nodes as virtual machines, bare metal or provider-managed capacity. Node operating system images from the standards catalogue. The <span data-source="kubernetes-documentation">Kubernetes documentation</span> describes the components.

**Why it is needed.** The control plane is the hardest part to run well. Managed services take it over, which is the main reason most enterprises use them in the cloud.

<a id="sec_6_1_2"></a>

### 6.1.2 Node Pools

**Definition.** A node pool is a group of nodes with the same machine type and settings within a cluster.

**Purpose.** It matches capacity to workload needs within one cluster.

**What it includes.** General-purpose pools. Pools with more memory, accelerators or local disks. Spot pools for interruptible work. Labels and taints that steer workloads to the right pool. Autoscaling per pool.

**Why it is needed.** Pools let one cluster serve varied workloads. Too many pools fragment capacity and raise costs; a few well-chosen ones usually suffice.

<a id="sec_6_1_3"></a>

### 6.1.3 Zones and Cluster Availability

**Definition.** Zones and cluster availability describe how a cluster spreads its control plane and nodes across availability zones.

**Purpose.** It keeps the cluster and its workloads running when a zone fails.

**What it includes.** Regional control planes across three zones. Node pools in every zone. Topology spread rules for workloads. Storage that follows workloads across zones or stays zonal (<a href="ch07-storage-and-stateful-workloads.md#sec-storage-and-state">Chapter 7</a>). Capacity to lose one zone.

**Why it is needed.** A regional cluster with zonal storage can still lose stateful workloads in a zone failure. The resilience view must show both.

<a id="sec_6_1_4"></a>

### 6.1.4 Platform Services in the Cluster

**Definition.** Platform services in the cluster are the shared components every workload relies on, such as ingress, policy, observability and secrets.

**Purpose.** They give teams a ready, consistent environment.

**What it includes.** Ingress or gateway controllers (<a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>). Policy engines for admission control. Agents for logs, metrics and traces. Secret and certificate management. Service mesh, when used (<a href="ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a>). Autoscalers.

**Why it is needed.** Platform services are where clusters differ most and break most. Keeping them standard across clusters simplifies upgrades and support.

<a id="sec_6_1_5"></a>

### 6.1.5 Cluster Size Limits

**Definition.** Cluster size limits are the practical and documented maximums of nodes, pods and services in a cluster.

**Purpose.** They decide when to split workloads across clusters.

**What it includes.** Documented limits of the service or distribution. Practical limits from control plane load and upgrade time. Address space for pods and services (<a href="ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">Chapter 10</a>). Blast radius: how many services one cluster failure affects.

**Why it is needed.** Very large clusters are efficient until something goes wrong. A failed upgrade on a cluster with every service is an enterprise-wide outage.

**Example.** The retailer’s production clusters ran a regional control plane, three node pools (general, memory and spot) and nodes in three zones. Platform services were the same in every cluster, deployed from one set of code.

> [!WARNING]
>
> ### Common Pitfall
>
> The hand-tuned cluster. A team adjusts its cluster’s platform services by hand during incidents. A year later it cannot be upgraded with the others. Deploy platform services from code and keep them standard.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how the control plane of cloud clusters should be run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider-managed control plane | Most cloud clusters | Little operations; provider version schedule |
> | Self-run control plane | Special versions or settings are required | Full control; heavy operational work |
> | Provider-managed control plane and nodes | Teams want the least operations | Minimal work; fewer node options |

*Developed as a case:* [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/shared-clusters/index.html).

<a id="sec-multi-cluster-and-fleets"></a>

## 6.2 Multi-Cluster and Fleet Management

Enterprises run many clusters across regions, environments and sites. This section describes why, and how fleets are managed. <a href="#fig-6-2">Figure 6.2</a> shows clusters in regions and sites managed from one source of configuration.



<a id="fig-6-2"></a>

![A fleet: clusters in regions and sites managed from one source of configuration](../../assets/diagrams/rendered/ch06-fleet.png)

*Figure 6.2: A fleet: clusters in regions and sites managed from one source of configuration*



<a id="sec_6_2_1"></a>

### 6.2.1 Reasons for Several Clusters

**Definition.** Reasons for several clusters are the needs that justify splitting workloads across clusters rather than sharing one.

**Purpose.** They keep the number of clusters tied to real needs.

**What it includes.** Regions and sites. Production separated from non-production. Strong isolation for regulated or sensitive workloads. Different lifecycles, such as edge clusters. Limits on cluster size and blast radius. Very different capacity needs, such as accelerators.

**Why it is needed.** Each cluster costs upgrade work, platform services and capacity overhead. Split for failure, security or lifecycle reasons, not for team convenience.

<a id="sec_6_2_2"></a>

### 6.2.2 Fleet Management

**Definition.** <span data-term="fleet-management">Fleet management</span> is managing many clusters as one estate, with shared configuration, policies and upgrades.

**Purpose.** It keeps clusters consistent as their number grows.

**What it includes.** Cluster creation from templates. Platform services and policies applied from one repository. Grouping of clusters by environment, region or site. Staged upgrades across groups. Inventory and health of every cluster.

**Why it is needed.** Ten clusters managed by hand drift apart within months. Fleet tools and GitOps (the *Infrastructure Engineering Handbook*) keep them aligned.

<a id="sec_6_2_3"></a>

### 6.2.3 Upgrades across a Fleet

**Definition.** Upgrades across a fleet are the process of moving every cluster to newer Kubernetes and platform service versions.

**Purpose.** It keeps clusters supported and secure.

**What it includes.** Kubernetes minor releases about three times a year, each supported for a limited period. Provider support windows for managed services. Staged rings: test clusters, non-production, then production. Checks for deprecated APIs before each upgrade. Rollback plans.

**Why it is needed.** Upgrades are the largest recurring cost of Kubernetes. Fleets that fall behind face forced upgrades on the provider’s schedule.

<a id="sec_6_2_4"></a>

### 6.2.4 Workload Placement across Clusters

**Definition.** Workload placement across clusters is deciding which cluster each workload runs in and how it moves between them.

**Purpose.** It spreads load and recovery across the fleet.

**What it includes.** Placement rules by environment, region and sensitivity. Active and standby deployments in two regions. Traffic steering between clusters (<a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>). Tools that deploy one workload to several clusters.

**Why it is needed.** Multi-cluster deployment adds complexity. Use it where recovery or latency needs justify it, not by default.

<a id="sec_6_2_5"></a>

### 6.2.5 Market Examples of Fleet Managers

**Definition.** Market examples of fleet managers are current products that manage many Kubernetes clusters from one place.

**Purpose.** They help architects find options to evaluate.

**What it includes.** Criteria: clusters across providers and sites, policy and configuration distribution, upgrade orchestration and licence. Examples follow.

**Why it is needed.** Provider fleet tools fit clusters on one provider. Neutral tools fit fleets that span providers and edge sites.

<a id="tbl-6-1"></a>



Table 6.1: Market examples of Kubernetes fleet managers (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Provider fleet services | <span data-product="azure-kubernetes-fleet-manager">Azure Kubernetes Fleet Manager</span>, <span data-product="gke-fleet-management">GKE fleet management</span> | Integration with one provider’s clusters; limited reach beyond it |
| Neutral fleet managers | <span data-product="open-cluster-management">Open Cluster Management</span>, <span data-product="rancher">Rancher</span> | Clusters on any provider and at the edge; self-run or commercial support |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** By year 2 the retailer ran four shared clusters: production and non-production in each EU region. Two dedicated clusters served the data and AI platforms. All six, and the 220 store edge clusters, took configuration from one fleet repository.

> [!WARNING]
>
> ### Common Pitfall
>
> Clusters as pets. Twelve clusters are created by different projects over two years. Each has different versions and add-ons, and upgrades take a quarter. Manage clusters as a fleet from the start.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how often to upgrade production clusters.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Every minor release, staged | Strong automation and testing | Always current; frequent change |
> | Every second minor release | Moderate automation | Fewer upgrades; larger jumps with more deprecations |
> | Only when support ends | Weak automation | Least frequent; forced and risky upgrades |

*Developed as a case:* [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/shared-clusters/index.html).

<a id="sec-tenancy"></a>

## 6.3 Tenancy on Kubernetes

Most clusters host workloads from several teams. This section describes how to share clusters safely and fairly. <a href="#fig-6-3">Figure 6.3</a> shows the tenancy controls applied to each namespace.



<a id="fig-6-3"></a>

![Tenancy controls: namespaces with quotas, policies, network rules and roles](../../assets/diagrams/rendered/ch06-tenancy.png)

*Figure 6.3: Tenancy controls: namespaces with quotas, policies, network rules and roles*



<a id="sec_6_3_1"></a>

### 6.3.1 Namespaces as Tenancy Units

**Definition.** A namespace is a named scope within a cluster that groups workloads and their settings.

**Purpose.** It is the basic unit for sharing a cluster among teams or applications.

**What it includes.** One or more namespaces per team or application. Labels for owner, cost centre and data classification. Defaults applied at creation, such as quotas and policies. Self-service creation through the platform.

**Why it is needed.** Namespaces separate names and settings, not security. Quotas, policies, network rules and roles must be added to make them real boundaries.

<a id="sec_6_3_2"></a>

### 6.3.2 Resource Quotas and Limits

**Definition.** Resource quotas and limits cap the CPU, memory and object counts that a namespace and its workloads can use.

**Purpose.** They stop one tenant from starving others.

**What it includes.** Quotas per namespace. Default requests and limits per container. Priority classes for critical workloads. Policies that reject workloads without requests. Capacity reports per team.

**Why it is needed.** Without requests and limits, the scheduler cannot place workloads fairly, and a runaway job can evict critical pods. Enforce them by policy.

<a id="sec_6_3_3"></a>

### 6.3.3 Admission Policies

**Definition.** Admission policies are rules checked when workloads are created or changed, which reject or modify configurations that break the platform’s rules.

**Purpose.** They enforce security and design rules before workloads run.

**What it includes.** Bans on privileged containers and host access. Required labels and resource requests. Allowed image registries. Required runtime classes for untrusted code (<a href="ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a>). Policy engines that express rules as code.

**Why it is needed.** Admission policies are fitness functions at the cluster door (<a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>). They catch configurations that reviews never see.

<a id="sec_6_3_4"></a>

### 6.3.4 Network Isolation between Tenants

**Definition.** Network isolation between tenants restricts which workloads can talk to each other inside a cluster.

**Purpose.** It stops a compromised workload from reaching other teams’ services.

**What it includes.** Default-deny network policies per namespace. Allowed flows declared by teams. Controls on traffic leaving the cluster. Mesh policies based on workload identity, when a mesh is used (<a href="ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a>).

**Why it is needed.** Kubernetes allows all traffic between pods by default. A default-deny rule turns that into an explicit list of allowed paths.

<a id="sec_6_3_5"></a>

### 6.3.5 Hard and Soft Tenancy

**Definition.** Hard and soft tenancy describe how strongly tenants are separated: soft tenancy shares a cluster with controls; hard tenancy uses separate clusters or strong isolation.

**Purpose.** It matches separation strength to the trust between tenants.

**What it includes.** Soft tenancy for teams of one enterprise. Hard tenancy for customers, regulated data or untrusted code. Virtual clusters as a middle option that gives tenants their own control plane on shared nodes. Separate node pools for sensitive tenants.

**Why it is needed.** Teams in the same enterprise usually fit soft tenancy. External tenants and untrusted code need hard tenancy.

**Example.** From year 2, each retailer team received namespaces with quotas, default-deny network policies and roles scoped to them. The order platform’s first cluster had been flat in year 1 (<a href="ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a>). Admission policies rejected workloads without resource requests or from unapproved registries.

> [!WARNING]
>
> ### Common Pitfall
>
> Namespaces without quotas. A data team runs a large job in the shared production cluster. It consumes most of the memory, and order pods are evicted during the evening peak. Enforce requests, limits and quotas.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how to separate workloads that handle sensitive data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Dedicated node pool in a shared cluster | Sensitive data; trusted code | Some separation at low cost; shared control plane |
> | Dedicated cluster | Regulated data or strict audit needs | Strong separation; more clusters to run |
> | Virtual cluster on shared nodes | Tenants need their own control plane | Tenant autonomy; added platform complexity |

*Developed as a case:* [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/shared-clusters/index.html).

<a id="sec-managed-self-managed-distributions"></a>

## 6.4 Managed, Self-Managed and Distributions

Kubernetes comes as provider services, distributions and upstream releases. This section describes the options and when each fits. <a href="#fig-6-4">Figure 6.4</a> orders the ways to get Kubernetes, from provider-managed to self-built.



<a id="fig-6-4"></a>

![Ways to get Kubernetes, from provider-managed to self-built](../../assets/diagrams/rendered/ch06-options.png)

*Figure 6.4: Ways to get Kubernetes, from provider-managed to self-built*



<a id="sec_6_4_1"></a>

### 6.4.1 Managed Kubernetes Services

**Definition.** Managed Kubernetes services are provider offerings that run the control plane and integrate clusters with the provider’s other services.

**Purpose.** They remove control plane operations and ease integration.

**What it includes.** Managed control planes with service levels. Integration with identity, networking, load balancers and storage. Node management options, from customer-managed to provider-managed. Version support windows. Charges per cluster and for nodes.

**Why it is needed.** Managed services are the default for cloud clusters. Their integrations are also ties to the provider, which matter for portability (<a href="ch21-multi-cloud-and-portable.md#sec-portable-solutions">Chapter 21</a>).

<a id="sec_6_4_2"></a>

### 6.4.2 Distributions

**Definition.** A Kubernetes distribution is a vendor-supported package of Kubernetes with chosen components, tools and support, installable in many places.

**Purpose.** It gives one consistent platform across clouds, data centres and edge sites.

**What it includes.** Upstream Kubernetes with selected networking, storage and security components. Installers and upgrade tools. Developer and operations tools. Commercial support. Versions for data centres, clouds and edge.

**Why it is needed.** Distributions suit enterprises that want the same platform everywhere or must run on premises. They cost licences and platform skills.

<a id="sec_6_4_3"></a>

### 6.4.3 Lightweight Distributions for the Edge

**Definition.** Lightweight distributions are small Kubernetes packages designed for edge sites, small machines and limited networks.

**Purpose.** They bring the same deployment model to stores, plants and devices.

**What it includes.** Single binaries with low memory use. Embedded or simple state stores. Operation on one or two nodes. Tolerance of intermittent connections. <a href="ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">Chapter 9</a> covers edge solutions.

**Why it is needed.** Lightweight distributions make edge sites part of the fleet. They trade some features for footprint.

<a id="sec_6_4_4"></a>

### 6.4.4 Choosing an Option

**Definition.** Choosing an option is deciding which kind of Kubernetes each part of the estate uses.

**Purpose.** It balances operational work, consistency and cost.

**What it includes.** Managed services in the cloud. A distribution where the same platform must run on premises and in clouds. Lightweight distributions at the edge. Self-built clusters only with strong reasons and skills. Common tools across all, such as GitOps and policy.

**Why it is needed.** Mixing managed services and distributions is common. Common tools for deployment, policy and observability make the mix manageable.

<a id="sec_6_4_5"></a>

### 6.4.5 Market Examples of Kubernetes Offerings

**Definition.** Market examples of Kubernetes offerings are current managed services and distributions.

**Purpose.** They help architects find options to evaluate.

**What it includes.** Criteria: where it runs, control plane model, support, licence and integration with existing tools. Examples follow.

**Why it is needed.** Managed services differ in integrations and node options. Distributions differ in components, support and price.

<a id="tbl-6-2"></a>



Table 6.2: Market examples of Kubernetes services and distributions (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Managed services | <span data-product="amazon-eks">Amazon EKS</span>, <span data-product="azure-kubernetes-service">Azure Kubernetes Service</span>, <span data-product="google-kubernetes-engine">Google Kubernetes Engine</span>, <span data-product="oracle-kubernetes-engine">OCI Kubernetes Engine</span> | Node management options, integrations and version policies differ |
| Distributions | <span data-product="canonical-kubernetes">Canonical Kubernetes</span>, <span data-product="red-hat-openshift">Red Hat OpenShift</span>, <span data-product="rke2">RKE2</span> | Components, tools, support model and licence differ |
| Lightweight distributions | <span data-product="k3s">K3s</span>, <span data-product="k0s">k0s</span>, <span data-product="microk8s">MicroK8s</span> | Footprint, high-availability options and support differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer used its primary provider’s managed Kubernetes service in both EU regions and a lightweight distribution on store nodes. It did not run Kubernetes on premises, because the data centre was closing.

> [!WARNING]
>
> ### Common Pitfall
>
> A distribution for its own sake. A team installs a commercial distribution on cloud virtual machines for portability. It pays licences and runs control planes that the provider would have run. Use managed services unless portability or on-premises needs are real.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide the Kubernetes option for cloud clusters.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider-managed service | Cloud-only clusters | Least work; provider ties |
> | Distribution on cloud machines | Same platform needed on premises and in clouds | Consistency; licences and more operations |
> | Provider service for most, distribution where needed | Mixed estates | Fit per place; two operating models |

<a id="sec-alternatives-to-kubernetes"></a>

## 6.5 Alternatives to Kubernetes

Kubernetes is powerful and demanding. This section describes when other options serve better. <a href="#fig-6-5">Figure 6.5</a> matches simpler needs to simpler runtimes than Kubernetes.



<a id="fig-6-5"></a>

![When Kubernetes is not needed: simpler runtimes for simpler needs](../../assets/diagrams/rendered/ch06-alt.png)

*Figure 6.5: When Kubernetes is not needed: simpler runtimes for simpler needs*



<a id="sec_6_5_1"></a>

### 6.5.1 The Cost of Kubernetes

**Definition.** The cost of Kubernetes is the skills, operations and complexity it adds beyond running containers.

**Purpose.** It sets the bar a workload must clear to justify Kubernetes.

**What it includes.** Cluster upgrades and platform services. Skills in networking, storage and security on Kubernetes. Configuration volume in manifests and charts. Debugging across many layers. Platform team staffing.

**Why it is needed.** For a platform serving many teams, the cost is shared and worth it. For one team with a few services, it often is not.

<a id="sec_6_5_2"></a>

### 6.5.2 Serverless and Managed Containers as Alternatives

**Definition.** Serverless and managed containers as alternatives are the use of higher-level container services instead of Kubernetes.

**Purpose.** They give container packaging without cluster operations.

**What it includes.** Serverless containers for request-driven services. Managed container services for steady services. Functions for event-driven tasks (<a href="ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a>). Limits on features such as operators and custom scheduling.

**Why it is needed.** Many teams that ask for Kubernetes need containers. Offering a higher-level service often meets the need with a fraction of the work.

<a id="sec_6_5_3"></a>

### 6.5.3 Other Orchestrators

**Definition.** Other orchestrators are schedulers besides Kubernetes that run containers and other workloads across machines.

**Purpose.** They offer simpler operation for some estates.

**What it includes.** General schedulers that run containers, virtual machines and binaries. Simple clustering built into container engines. Smaller ecosystems and fewer managed offerings. Licence changes that affect some products.

**Why it is needed.** Other orchestrators can be simpler to run. Their smaller ecosystems and limited managed services make them a niche choice for most enterprises.

<a id="sec_6_5_4"></a>

### 6.5.4 Virtual Machines as an Alternative

**Definition.** Virtual machines as an alternative is running containerized or plain applications on machines in scaling groups without an orchestrator.

**Purpose.** It suits a few large, stable workloads.

**What it includes.** Immutable machine images. Scaling groups and load balancers. One application per machine group. Simple deployment by replacing machines.

**Why it is needed.** For a handful of large services, machine groups can be simpler than Kubernetes. They lack the density and flexibility that many small services need.

<a id="sec_6_5_5"></a>

### 6.5.5 Deciding per Team

**Definition.** Deciding per team is matching each team’s runtime to its number of services, skills and needs.

**Purpose.** It avoids forcing one runtime on every team.

**What it includes.** The compute decision method (<a href="ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a>). A shared Kubernetes platform for teams with many services. Higher-level services for small teams. A review when a team’s needs grow.

**Why it is needed.** A shared platform run by a platform team changes the calculation. Teams consume Kubernetes without running it, which lowers the bar.

**Example.** Of the retailer’s 14 delivery teams in year 2, nine deployed to the shared Kubernetes platform. Four used serverless containers and functions, and one ran packaged software on virtual machines.

> [!WARNING]
>
> ### Common Pitfall
>
> Kubernetes as a badge. A small team insists on its own cluster to learn Kubernetes. Its two services suffer outages from upgrade mistakes. Use the shared platform or a higher-level service.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide whether a small team should use Kubernetes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared platform run by a platform team | A shared platform exists | Kubernetes benefits without operations |
> | Serverless or managed containers | No shared platform; few services | Simple; fewer features |
> | Own cluster | Team needs special features and has skills | Full control; heavy cost for a small team |

<a id="sec-cluster-per-team-or-environment"></a>

## 6.6 Worked Example — One Cluster per Team or One per Environment

**Context and constraints.** In year 1 the retailer’s platform team prepared Kubernetes for wave 3. Fourteen delivery teams would deploy about 180 services. Online ordering had a 4-hour impact tolerance, and the strategy set two EU regions. The platform team had six engineers.

**Approach.** The team compared a cluster per team with shared clusters per environment and region. It estimated upgrade work, capacity overhead, isolation and cost.

<a id="tbl-6-3"></a>



Table 6.3: Options for the retailer’s cluster layout

| Option | Clusters | Upgrade work per year | Capacity overhead | Isolation |
|:---|:---|:---|:---|:---|
| Cluster per team, per environment, per region | 56 | About 170 cluster upgrades | High: many small clusters | Strong between teams |
| Shared per environment and region | 4 | About 12 cluster upgrades | Low | Soft tenancy with controls |
| Shared, plus dedicated where needed | 6 | About 18 cluster upgrades | Low | Soft tenancy; dedicated for data and AI |



**Decisions.** The platform team chose shared clusters per environment and region, plus dedicated clusters for the data and AI platforms. Teams received namespaces with quotas, network policies and roles. From year 2, upgrades ran three times a year in rings: non-production, then production one region at a time (the *Infrastructure Engineering Handbook*, <a href="ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a> (Extending and Operating Clusters)). <a href="#fig-6-6">Figure 6.6</a> shows the shared clusters per environment and region and the noisy neighbour incident.



<a id="fig-6-6"></a>

![Shared clusters per environment and region. Dashed arrows: the noisy neighbour incident and its fix](../../assets/diagrams/rendered/ch06-clusters.png)

*Figure 6.6: Shared clusters per environment and region. Dashed arrows: the noisy neighbour incident and its fix*



**Failure scenario.** In month 15 a reporting job deployed without resource requests consumed most of the memory on production nodes in the primary region. The scheduler evicted order pods during the evening peak, and checkout errors rose for 25 minutes. Admission policies were changed to reject workloads without requests and limits, and every namespace received a quota.

**Outcome.** The six clusters served about 180 services by the end of year 2, with 18 cluster upgrades a year. The shared model needed about a tenth of the upgrade work of a cluster per team.

> [!NOTE]
>
> ### Review Checklist — Kubernetes Platform Architecture
>
> - □ The Kubernetes platform has an owner, users and a roadmap.
> - □ Cluster boundaries follow failure, security and lifecycle needs.
> - □ Control planes are provider-managed in the cloud unless a reason is recorded.
> - □ Clusters are managed as a fleet from one source of configuration.
> - □ Upgrades run in staged rings on a regular schedule.
> - □ Namespaces have quotas, default-deny network policies and scoped roles.
> - □ Admission policies reject workloads without requests, limits or approved images.
> - □ Teams that do not need Kubernetes features use higher-level services.

*Developed as a case:* [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/shared-clusters/index.html).

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- A Kubernetes platform is a product; clusters are its units of failure, upgrade and security.
- Fleets need one source of configuration and staged upgrades.
- Soft tenancy uses namespaces, quotas, policies and network rules; hard tenancy uses separate clusters or strong isolation.
- Managed services suit the cloud; distributions suit consistent platforms across places; lightweight distributions suit the edge.
- Teams that need containers but not Kubernetes features are better served by higher-level services.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  How many clusters do you run, and which exist for convenience rather than need?
2.  How far behind the current Kubernetes release is your oldest production cluster?
3.  Which namespaces in your shared clusters have no quotas?
4.  Which teams run their own clusters, and could a shared platform serve them?
5.  Who owns upgrades of your platform services?

<a id="sec_6_8"></a>

## 6.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 17](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch17-platform-architecture.md#sec_ch_17) (Platform Architecture): platforms as products for delivery teams.
- *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security): securing clusters and workloads.
- <span data-source="kubernetes-documentation">Kubernetes documentation</span>: components, tenancy and policies.
- <span data-source="ctad-2023-cncf-platforms-white">CNCF Platforms White Paper</span>: internal platforms and their capabilities.

---

← [5. Choosing Compute](ch05-choosing-compute.md) · [Contents](../../README.md) · [7. Storage and Stateful Workloads](ch07-storage-and-stateful-workloads.md) →
