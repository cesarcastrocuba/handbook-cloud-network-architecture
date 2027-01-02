← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →

<a id="sec_app_h"></a>

# Appendix H — Glossary of Terms

Terms are listed alphabetically. The last column points to the section that defines or discusses each term. Terms of cloud strategy, such as landing zone or exit plan, are defined in the glossary of the *Enterprise Cloud Strategy Handbook*. Security terms are defined in the *Security Architecture Handbook*, and data terms in the books of the data trilogy.

The definitions describe how this book uses a term. Where a standard defines the same term, that definition prevails in its own field. The definitions are shared with the other handbooks through the library’s dictionary.

<a id="sec_h_1"></a>

## H.1 Terms

<!-- library:glossary terms -->

<a id="tbl-h-1"></a>



Table H.1: Terms defined in this handbook

| Term | Meaning | Defined in |
|:---|:---|:---|
| Agent sandbox | An isolated environment where an agent runs code or commands without access to systems outside the allowed scope. | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec_8_4_1">8.4.1</a> |
| Anycast | A routing method in which the same address is announced from many locations, so that each user reaches the nearest one. | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec_13_2_1">13.2.1</a> |
| Architecture decision record | A document of one significant decision: its context, the options considered, the choice and its consequences (ADR). | <a href="../chapters/ch22-documenting-infrastructure.md#sec_22_3_1">22.3.1</a> |
| Architecture fitness function | An automated check that measures how well a system meets a chosen architectural characteristic, with a threshold, an owner and a mode. | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec_4_4_1">4.4.1</a> |
| Autoscaling | The automatic adjustment of the number or size of instances according to load. | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec_17_2_1">17.2.1</a> |
| Zone | A separate data centre or group of data centres within a cloud region, with independent power, cooling and network. | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec_3_2_2">3.2.2</a> |
| Blast radius | The share of users, services or data affected when a component fails. | <a href="../chapters/ch15-availability-and-multi-zone.md#sec_15_1_4">15.1.4</a> |
| Region | A geographic area where a cloud provider runs a set of zones, with its own services and control systems. | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec_3_2_1">3.2.1</a> |
| Content delivery network | A distributed set of edge caches that serve content to users from locations close to them (CDN). | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec_13_3_1">13.3.1</a> |
| Cut-over | The moment and procedure by which an application switches from its old place to its new one. | <a href="../chapters/ch20-migrating-workloads.md#sec_20_2_1">20.2.1</a> |
| Data gravity | The tendency of large datasets to attract the applications and services that use them, because moving the data is slow and costly. | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec_7_4_5">7.4.5</a> |
| Data transfer charge | A fee for moving data between zones, regions, providers or the internet. | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec_18_3_1">18.3.1</a> |
| Decommissioning | The planned removal of infrastructure, including its data, addresses, rules, records and contracts. | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec_23_2_1">23.2.1</a> |
| Diagrams as code | Diagrams described in text files that tools render, kept in version control. | <a href="../chapters/ch22-documenting-infrastructure.md#sec_22_2_1">22.2.1</a> |
| East-west traffic | The traffic between services, workloads and data stores inside an environment, as opposed to traffic entering or leaving it. | <a href="../chapters/ch14-service-to-service-networking.md#sec_14_1_1">14.1.1</a> |
| eBPF | A technology that runs sandboxed programs inside the operating system kernel, triggered by events such as network packets. | <a href="../chapters/ch14-service-to-service-networking.md#sec_14_3_1">14.3.1</a> |
| Envelope encryption | The encryption of data with a data key, which is itself encrypted with a master key held in a key service. | <a href="../chapters/ch19-identity-access-and-security.md#sec_19_4_3">19.4.3</a> |
| Error budget | The amount of unavailability an availability target allows in a period, used to balance reliability and change. | <a href="../chapters/ch15-availability-and-multi-zone.md#sec_15_5_5">15.5.5</a> |
| Failure domain | A set of components that can fail together because they share a cause, such as power, software or an operator. | <a href="../chapters/ch15-availability-and-multi-zone.md#sec_15_1_1">15.1.1</a> |
| Fleet management | Managing many clusters or sites as one estate, with shared configuration, policies and staged upgrades. | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec_6_2_2">6.2.2</a> |
| Gateway | The shared service through which uses reach models, with identity, limits, protection, records and fallback. | <a href="../chapters/ch12-load-balancing.md#sec_12_4_1">12.4.1</a> |
| Gateway API | A Kubernetes API for describing traffic entry and routing, with separate resources for the infrastructure, the gateway and the routes. | <a href="../chapters/ch12-load-balancing.md#sec_12_3_2">12.3.2</a> |
| Headroom | Spare capacity kept above the expected peak to absorb forecast errors, failures and sudden spikes. | <a href="../chapters/ch02-infrastructure-requirements.md#sec_2_2_4">2.2.4</a> |
| Hub and spoke | A network model that connects many spoke networks, one per account or solution, to a central hub that provides transit and shared services. | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec_10_2_1">10.2.1</a> |
| Immutable copy | A backup that cannot be changed or deleted for a retention period, even by administrators. | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec_16_3_2">16.3.2</a> |
| Isolated recovery environment | A separate domain, with its own identity and network, where clean copies are kept and services can be rebuilt after an attack. | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec_16_3_3">16.3.3</a> |
| Latency budget | The division of an end-to-end latency target among the components of a request path, each with a share its owner can test. | <a href="../chapters/ch02-infrastructure-requirements.md#sec_2_3_2">2.3.2</a> |
| Least privilege | The principle that each identity has only the permissions needed for its tasks, for as long as it needs them. | <a href="../chapters/ch19-identity-access-and-security.md#sec_19_2_1">19.2.1</a> |
| Load balancer | A component that receives traffic on one address and distributes it across several backend instances. | <a href="../chapters/ch12-load-balancing.md#sec_12_1_1">12.1.1</a> |
| MicroVM | A lightweight virtual machine with a minimal device model that starts in a fraction of a second and gives each workload its own kernel. | <a href="../chapters/ch05-choosing-compute.md#sec_5_4_1">5.4.1</a> |
| Multi-cloud | The use of more than one cloud provider; in its active form, the same workload runs on several providers at once. | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec_21_1_1">21.1.1</a> |
| Network policy | A rule that allows or denies traffic between workloads based on labels, namespaces, identities or addresses. | <a href="../chapters/ch14-service-to-service-networking.md#sec_14_5_1">14.5.1</a> |
| Private DNS | Name resolution for workloads, devices and services inside the enterprise’s networks. | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec_13_1_2">13.1.2</a> |
| Private endpoint | A private address through which workloads reach a provider’s platform service, such as a database, storage or AI model. | <a href="../chapters/ch11-connectivity-patterns.md#sec_11_2_1">11.2.1</a> |
| Rate limiting | The restriction of the number of requests a client, consumer or source can make in a period. | <a href="../chapters/ch12-load-balancing.md#sec_12_5_1">12.5.1</a> |
| Recovery time objective | The maximum time allowed to restore a service or data store after a disaster (RTO). | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec_16_1_1">16.1.1</a> |
| Reference architecture | A reusable description of building blocks, responsibilities and connections for a class of solutions. | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec_4_1_1">4.1.1</a> |
| Rehost | Moving an application to new infrastructure without changing it. | <a href="../chapters/ch20-migrating-workloads.md#sec_20_1_1">20.1.1</a> |
| Replatform | Moving an application while changing some parts to use cloud services, such as a managed database. | <a href="../chapters/ch20-migrating-workloads.md#sec_20_1_2">20.1.2</a> |
| Replication lag | The delay between a write in the primary and its appearance in a replica. | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec_16_4_2">16.4.2</a> |
| Rightsizing | The adjustment of the size and type of resources to match their measured use. | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec_18_4_1">18.4.1</a> |
| Runbook | A documented procedure for an operational task or failure, with steps, decisions and commands. | <a href="../chapters/ch22-documenting-infrastructure.md#sec_22_4_1">22.4.1</a> |
| Service mesh | An infrastructure layer that handles service-to-service communication: identity, encryption, routing, retries and telemetry. | <a href="../chapters/ch14-service-to-service-networking.md#sec_14_2_1">14.2.1</a> |
| Service quota | An adjustable limit that a cloud provider sets per account or region, such as compute cores or accelerators, raised on request. | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec_3_4_2">3.4.2</a> |
| Shared responsibility model | The division of tasks between a cloud provider and its customer for each service, from facilities and platform to data, identity and configuration. | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec_3_3_1">3.3.1</a> |
| Software carbon intensity | The emissions of software expressed per unit of work, such as per order or per request (SCI). | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec_23_3_2">23.3.2</a> |
| Solution infrastructure design | The set of decisions on where a solution runs, how its parts connect and how it meets its quality targets. | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec_1_1_1">1.1.1</a> |
| Spine-leaf | A network topology in which every leaf switch connects to every spine switch, giving equal paths between any two servers. | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec_10_4_1">10.4.1</a> |
| Telemetry pipeline | The components that collect metrics, logs and traces from sources, process them and send them to stores. | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec_17_5_1">17.5.1</a> |
| Unit cost | Cost divided by a business measure, such as an order, a store or an employee. | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec_18_2_1">18.2.1</a> |
| Warm standby | A recovery topology that runs a smaller, working copy of a solution in the recovery region, scaled up at failover. | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec_16_2_3">16.2.3</a> |
| Web application firewall | A component that inspects HTTP requests and blocks those that match attack patterns or violate rules (WAF). | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec_13_4_1">13.4.1</a> |
| Well-architected framework | A provider’s structured guide of design principles, questions and practices for building good cloud solutions, organized in pillars. | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec_4_2_1">4.2.1</a> |
| Workload identity | An identity given to an application or automation so that it can authenticate to services without stored secrets. | <a href="../chapters/ch19-identity-access-and-security.md#sec_19_1_2">19.1.2</a> |
| Zero-touch provisioning | Automatic configuration of a new or replacement device when it is plugged in, without skilled staff on site. | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec_9_5_2">9.5.2</a> |
| Zero trust network access | Access granted to specific applications, not to networks, after the user’s identity and device are verified. | <a href="../chapters/ch11-connectivity-patterns.md#sec_11_4_1">11.4.1</a> |



<!-- /library -->

---

← [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) · [Contents](../../README.md) · [Appendix I — Answers to the Review Questions](appendix-i-answers-to-the-review-questions.md) →
