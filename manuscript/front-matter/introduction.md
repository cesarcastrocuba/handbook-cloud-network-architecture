← [Document Control](document-control.md) · [Contents](../../README.md) · [The Cloud and Network Architect Role](cloud-network-architect-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for designing the infrastructure of one solution: where its code runs, where its data lives, how its parts connect and how it survives failures, peaks and attacks. Enterprise strategy decides providers, placement rules, landing zones and network standards. Every solution then has to turn those rules into a design that works on its busiest day and in its worst hour.

The decisions in this book are solution decisions. Virtual machines, containers, serverless or Kubernetes? Which storage for which data, and how is it replicated? How do services reach managed services without the internet? How does traffic move between regions without overloading the receiving side? Which resource lives in only one zone? What does one order cost in infrastructure? Which permissions does an agent get in a production account? This book gives each of these decisions a method, a vocabulary and a worked example.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help cloud, network and solution architects:

<div class="rc2-list-group">

1.  Turn business needs into measurable infrastructure requirements and check designs against reference architectures.
2.  Choose compute, Kubernetes platforms, storage and infrastructure for AI and agents for each workload.
3.  Design networks inside clouds and data centres, connectivity, traffic management, edge delivery and service-to-service networking.
4.  Design for availability, recovery, performance, cost and security, and prove each with tests and measures.
5.  Migrate workloads, keep them portable where it pays, document them and evolve them over time.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** Infrastructure requirements and reference architectures. Compute models, Kubernetes platform architecture, storage and stateful workloads, accelerators and agent sandboxes, hybrid and edge solutions. Virtual and data centre networks, peering and transit, private endpoints, VPNs and zero trust access, load balancing, global traffic, the Gateway API, API gateways, DNS, CDN and edge protection, service mesh and network policies. Availability, disaster recovery and rebuilding after attacks, capacity and observability, cost, identity and access. Migration, multi-cloud and portability, documentation and evolution.

**Out of scope.** Provider selection, contracts, landing zone design, enterprise network strategy and resilience tiers, which the *Enterprise Cloud Strategy Handbook* covers. Infrastructure code, cluster operations and network engineering, which the *Infrastructure Engineering Handbook* covers. Security controls in depth, which the *Security Architecture Handbook* describes, with [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) on network security and [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) on cloud security. Data stores and their recovery in depth, which the *Data Architecture Handbook* covers, with [Chapter 18](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery) on backup and disaster recovery. Internal developer platforms, daily operations and day-to-day cost management belong to a later series on platforms. Product manuals are also excluded, since they age faster than a book.

<a id="B_sec_cloud_and_network_archi_e78dbea418"></a>

## Cloud and Network Architecture and the Five Series

This handbook is the second book of the cloud and infrastructure series. The architecture trilogy decides what an organization builds. The security trilogy protects it. The AI trilogy covers software that contains models or is written with them. The data trilogy covers the data that all of them depend on. This series covers the ground they all run on, with the same descent from the enterprise through the solution to the code.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the cloud and infrastructure series

|  | Enterprise cloud strategy | Cloud and network architecture (this book) | Infrastructure engineering |
|:---|:---|:---|:---|
| Question | From whom, where and under which rules does the enterprise run its technology? | Which compute, storage and networks meet one solution’s needs? | How are servers, clusters and networks built and run as code? |
| Time horizon | Years | Months to years | Days to months |
| Typical artifacts | Strategy, placement policy, provider contracts, landing zone design, exit plans | Solution infrastructure designs, network designs, recovery designs | Modules, pipelines, cluster configuration, runbooks |
| Primary readers | Cloud strategists, enterprise architects, infrastructure and network leaders | Cloud, network and solution architects | Platform, cloud, systems and network engineers |



The books meet at seams. The *Enterprise Cloud Strategy Handbook* sets the providers, the placement rules, the landing zone design, the network standards and the resilience tiers. This book applies them to each solution. The *Infrastructure Engineering Handbook* builds them in code. <a href="../appendices/appendix-c-reference-models-and-viewpoints.md#sec_app_c">Appendix C</a> lists the seams.

The series also goes deeper than the earlier books. The *Solutions Architecture Handbook* gives the subject one chapter, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) on infrastructure and cloud architecture. This book treats each of its topics in a chapter of its own and links back to it.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are cloud architects, network architects and solution architects who design the infrastructure of systems. Platform engineers, security architects and site reliability engineers use the parts on compute, networks and quality attributes. Finance partners use the chapter on cost; resilience leads the chapters on availability and recovery.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Cloud architect | Compute, storage and quality attributes of solutions | The role; Chapters <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a>–<a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a> |
| Network architect | Networks, connectivity, traffic and edge | Chapters <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a>–<a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">14</a> |
| Solution architect | Requirements, reference designs and reviews | Chapters <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a>, <a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">2</a>, <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">4</a> and <a href="../chapters/ch22-documenting-infrastructure.md#sec-documenting-infrastructure">22</a> |
| Platform engineer | Kubernetes, storage, service networking | Chapters <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">6</a>, <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-storage-and-state">7</a> and <a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">14</a> |
| AI platform owner | Accelerators, model serving, agent sandboxes | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a> |
| Site reliability engineer | Availability, recovery, capacity, observability | Chapters <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">15</a>–<a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">17</a> |
| Security architect | Exposure, identity, keys, agent permissions | Chapters <a href="../chapters/ch11-connectivity-patterns.md#sec-connectivity-patterns">11</a>, <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-edge-delivery">13</a> and <a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a> |
| FinOps or finance partner | Cost drivers, unit costs, transfer charges | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a> |
| Migration lead | Patterns, cutover, data movement | <a href="../chapters/ch20-migrating-workloads.md#sec-workload-migration">Chapter 20</a> |



Readers should have worked with at least one cloud provider and know the basics of networks and Kubernetes. No vendor, provider or industry is assumed. Special terms are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Foundations | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a>–<a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">4</a> | What does a cloud and network architect decide, from what, and with which references? |
| II — Compute and Storage | <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a>–<a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">9</a> | Where does code run and where does state live? |
| III — Network Design | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a>–<a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">14</a> | How are networks inside clouds and data centres designed? |
| IV — Quality Attributes | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">15</a>–<a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a> | How do the design choices meet availability, recovery, performance, cost and security? |
| V — Delivery and Transition | <a href="../chapters/ch20-migrating-workloads.md#sec-workload-migration">20</a>–<a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">23</a> | How do solutions move, stay portable, get documented and evolve? |



- **The Cloud and Network Architect Role** describes what the role decides and with whom.
- **Part I (Chapters <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a>–<a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">4</a>)** covers foundations, infrastructure requirements, service models and building blocks, and reference architectures with well-architected reviews.
- **Part II (Chapters <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a>–<a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">9</a>)** covers compute, Kubernetes platforms, storage, infrastructure for AI and agent sandboxes, and hybrid and edge solutions.
- **Part III (Chapters <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a>–<a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">14</a>)** covers virtual and data centre networks, connectivity patterns, load balancing and traffic, DNS, CDN and edge delivery, and service-to-service networking.
- **Part IV (Chapters <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">15</a>–<a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a>)** covers availability, disaster recovery, performance and observability, cost, and identity and security by design.
- **Part V (Chapters <a href="../chapters/ch20-migrating-workloads.md#sec-workload-migration">20</a>–<a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">23</a>)** covers migration, multi-cloud and portability, documentation and the evolution of solutions.
- **Conclusions** draw the principles together. **Appendices <a href="../appendices/appendix-a-worked-solution-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-d-review-checklist.md#sec_app_d">D</a>** provide the worked cases with the canonical facts, artifact templates, reference models and a review checklist. **Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a>** provide patterns and anti-patterns, a decision catalog, the standards cited and the glossary. **<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a>** answers the review questions. **References** list the sources.

Every chapter follows the same anatomy. It opens with when to use it and a key takeaway. Its sections are made of units that say what a concept is, what it is for, what it includes and why it is needed. Each section adds an example, a common pitfall and a decision table. A worked example with a failure, a review checklist, a chapter review and further reading close the chapter.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows follow the reading sequence of the handbook.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Start the infrastructure design of a new solution | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a> |
| Turn “highly available and fast” into testable targets | <a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a> |
| Decide between managed services and running software yourself | <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a> |
| Prepare or run a well-architected review | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a> |
| Choose between virtual machines, containers, serverless and Kubernetes | <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a> |
| Decide how many clusters to run and who shares them | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">Chapter 6</a> |
| Choose storage or move a database to a managed service | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-storage-and-state">Chapter 7</a> |
| Host models or isolate code written by agents | <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a> |
| Design a store or factory system that works offline | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">Chapter 9</a> |
| Plan address ranges and networks for clusters in two regions | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">Chapter 10</a> |
| Reach managed services and models privately | <a href="../chapters/ch11-connectivity-patterns.md#sec-connectivity-patterns">Chapter 11</a> |
| Move traffic between regions or adopt the Gateway API | <a href="../chapters/ch12-load-balancing.md#sec-traffic-management">Chapter 12</a> |
| Speed up pages in many countries or protect the origin | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-edge-delivery">Chapter 13</a> |
| Encrypt service-to-service traffic or introduce a mesh | <a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a> |
| Find single points of failure in a multi-zone design | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">Chapter 15</a> |
| Plan recovery from a region failure or ransomware | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a> |
| Plan capacity for a peak or fix slow responses | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">Chapter 17</a> |
| Explain or cut transfer charges | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a> |
| Give an agent permissions in a cloud account | <a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a> |
| Plan a cutover with little downtime | <a href="../chapters/ch20-migrating-workloads.md#sec-workload-migration">Chapter 20</a> |
| Prove that a workload could run on another provider | <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-portable-solutions">Chapter 21</a> |
| Generate network diagrams from the accounts | <a href="../chapters/ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a> |
| Retire old infrastructure safely | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">Chapter 23</a> |
| Review a solution’s infrastructure design | <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**Service, platform and product.** A service is something a provider runs for the customer, such as a managed database. A platform is a shared environment that several solutions use, such as a Kubernetes cluster. A product is software or hardware the enterprise buys and runs. Account means the provider’s unit of isolation and billing, which some providers call a subscription or a project.

**Figures.** Boxes are components, networks, sites or steps. Solid arrows show the main flow or dependency. Dashed arrows show a secondary path: in worked examples, the failure path and its fix; elsewhere, an occasional flow named by its label. The blue box marks the subject of the figure or the chosen design. Figures are sized so that their text prints at 8 points or more.

**Terms.** Zone means an availability zone within a cloud region. A solution is a system that serves a business purpose, such as the order platform; it may span several accounts and clusters.

**Numbers.** All figures of the reference scenario are illustrative. Prices, limits and capacities depend on providers and contracts and must be checked in each case. Orders of magnitude are given as orientation.

**Products.** The teaching text stays neutral and names categories, criteria and standards. Products and services appear only in tables marked “Market examples (as of December 2026)”. They are listed alphabetically, with open-source software where it exists. They are examples, not recommendations, and each is listed in the shared library. Licences and offers change, so the provider’s current documentation always decides.

**Cross-references.** References such as “<a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-multi-cluster-and-fleets">Section 6.2</a>” point within this handbook. References to books of the other series name the book and link to the exact chapter or section in its published edition. References to the sibling books of this series name the book, the chapter and its title; they become keyed links once all three books are listed in the library.

**Sources.** Each chapter lists its further reading. The References bring all sources together.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All handbooks of the five series use the same organization. It is a fictitious, mid-size omnichannel retailer, described in the *Enterprise Architecture Handbook*. For this book, the following assumptions matter:

- The retailer sells through about 220 stores of its own and an acquired chain, plus franchise stores, a web shop, a mobile app and a marketplace, in nine countries of Europe. It handles about 38,000 online orders on a normal day and about 190,000 on Black Friday.
- Its primary public cloud runs in two EU regions with three zones each. A European provider holds daily exports for the exit plan. Two colocation hubs connect stores, warehouses and clouds. The owned primary data centre closes in month 30.
- The order platform, built in year 1, is the main solution of the book: managed Kubernetes in three zones, a managed relational database with a standby in another zone and a replica in the second region, a CDN with web protection and a global entry.
- Its tier 1 services must recover in the second region within 4 hours. Stores must sell offline when the wide-area network fails. Online ordering has a 99.9 % monthly target.
- A cyber recovery vault in a separate cloud organization, described in the *Security Architecture Handbook*, holds immutable copies. An AI platform with a model gateway, described in the *Enterprise AI Governance Handbook*, serves the retailer’s AI use cases and agents.

Each chapter develops one step in this environment and shows at least one failure. The failures are not decoration. Most of the rules in this book were derived from one. <a href="../appendices/appendix-a-worked-solution-cases.md#sec_app_a">Appendix A</a> assembles the examples into cases and lists the canonical facts.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Cloud and Network Architect Role](cloud-network-architect-role.md) →
