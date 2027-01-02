← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Solution Infrastructure Artifact Templates](appendix-b-artifact-templates.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Solution Cases on the Reference Scenario

The chapters develop the infrastructure of the reference retailer’s solutions one decision at a time. This appendix assembles those steps. <a href="#sec_a_1">A.1</a> describes the solutions and the teams. <a href="#sec_a_2">A.2</a> shows the order platform before and after the three years of the cases. A.3 groups the failures, A.4 lists the canonical facts and A.5 indexes the cases by chapter.

All figures are illustrative. They describe a fictitious company and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Solutions and Teams

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the companion series. In year 1 it named cloud and network architects for its four largest solutions: the order platform, the store edge platform, the data platform and the integration platform. The AI platform followed in year 2.

<a id="tbl-a-1"></a>



Table A.1: Teams in the cases

| Team | Responsible for | Appears above all in |
|:---|:---|:---|
| Order platform architects and eight service teams | Web shop, checkout, accounts, partner and mobile APIs | Chapters <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a>, <a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">2</a>, <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">4</a>, <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a>, <a href="../chapters/ch12-load-balancing.md#sec-traffic-management">12</a>, <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">15</a>–18 |
| Platform team | Shared Kubernetes clusters, fleet, gateways, mesh | Chapters <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">6</a>, <a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">14</a> and <a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a> |
| Store technology | Store edge platform, tills and handhelds | Chapters <a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">2</a> and <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">9</a> |
| Network team | Hubs, colocation fabrics, interconnects, DNS | Chapters <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a>, <a href="../chapters/ch11-connectivity-patterns.md#sec-connectivity-patterns">11</a> and <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-edge-delivery">13</a> |
| Data platform | Analytics, order archive, forecasting | Chapters <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-storage-and-state">7</a>, <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-aware-design">18</a> and <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-portable-solutions">21</a> |
| AI platform | Model gateway, agent runtimes, sandboxes | Chapters <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">8</a>, <a href="../chapters/ch11-connectivity-patterns.md#sec-connectivity-patterns">11</a> and <a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a> |
| Security and resilience | Vault, recovery tests, permissions | Chapters <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> and <a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a> |



<a id="sec_a_2"></a>

## A.2 The Order Platform before and after

<a id="tbl-a-2"></a>



Table A.2: The order platform at go-live and in year 3

| Aspect | Go-live (years 1–2) | Year 3 |
|:---|:---|:---|
| Compute | Managed Kubernetes in three zones; search on 12 virtual machines until month 20; four virtual machines for invoices and carrier file transfer | Shared clusters only; last virtual machines retired in month 34 |
| Regional failover | 5 hours 40 minutes in month 14, with manual steps | 1 hour 50 minutes from the decision in tests; used in the year 3 outage |
| Traffic entry | Regional balancer, manual DNS change for failover | Global anycast entry, weights moved in steps |
| Service networking | Flat cluster network | Default deny, strict mutual TLS for all 38 services |
| Payment egress | One NAT gateway in one zone | NAT per zone, pooled connections |
| Product images | Cache key with every parameter | Lean key, 96 % hit ratio |
| Transfer charges | About EUR 41,000 a month | About EUR 19,000 a month |
| Rebuild from the vault | Not tested | 22 hours in the month 33 exercise |
| Decision records | 31 | 58, nine superseding earlier ones |



<a id="sec_a_3"></a>

## A.3 The Failures Together

<a id="tbl-a-3"></a>



Table A.3: The failures of the worked examples by group (chapter numbers in brackets)

| Group | Failures | Lesson |
|:---|:---|:---|
| Single points behind redundancy | Identity in one region (1); NAT gateway and cache in one zone (15); network diagram that hid it (22) | Trace dependencies from flows and accounts, not diagrams |
| Limits under load | Search reindex hit a quota (3); pods ran out of addresses (10); scale-up overloaded the standby (12); NAT ports exhausted on Black Friday (17) | Test at peak with real paths, and plan quotas, addresses and ports |
| Assumptions about time | Handheld sessions expired offline (9); promotions an hour early from local times (7); flow checks that missed a monthly job (14) | Test longer than the design limit and over full business cycles |
| Hidden callers and paths | Shared ticket token (8); DNS zone linked in one region (11); warehouse jobs on the old database (20); carrier firewall with the old address (23) | Separate identities, check every region and make old systems fail loudly |
| Cost and data paths | Spot capacity scarce in December (5); tracking tags in the cache key (13); zone-aware routing overloaded one zone (18); raw data across providers (21) | Put fallbacks, volumes and charges into the design |
| Control of automation | Job without resource requests evicted checkout pods (6); agent in a human group deleted a policy (19); rebuild that depended on the production registry (16) | Guardrails, own identities and copies that production cannot reach |



<a id="sec_a_4"></a>

## A.4 Canonical Facts

<a id="tbl-a-4"></a>



Table A.4: Canonical facts of the reference scenario in this book

| Fact | Value | Chapters |
|:---|:---|:---|
| Online orders | About 38,000 on a normal day; about 190,000 on Black Friday, about 210,000 planned in year 3 | <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">4</a>, <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">17</a> |
| December peak | Peak hour about four times the yearly average hour; Black Friday peak hour about 12 times | <a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">2</a>, <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">17</a> |
| Order platform targets | 99.9 % a month; checkout below 800 ms at the 95th percentile; no data loss and minutes of interruption for a zone failure; RPO 5 minutes and RTO 1 hour for database corruption; RPO 5 minutes and RTO 4 hours for a regional failure; 24 hours for a destructive attack | <a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">2</a>, <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> |
| Order platform design | Six weeks, six views, 31 decision records, nine automated checks | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a> |
| Load per order | About nine service calls and four database writes | <a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">2</a>, <a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">14</a>, <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">17</a> |
| Order database | Managed relational engine; standby in another zone; replica in the second EU region with lag below 20 seconds | <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-storage-and-state">7</a>, <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> |
| Shared clusters | Four shared (production and non-production in two regions) and two dedicated (data, AI) | <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">6</a> |
| Order platform network | A /20 per region; non-routed /16 pod range per cluster; about 1,400 routable addresses used | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a> |
| Colocation hubs | Two by month 24, each with two 10 Gbit/s interconnects to two provider locations; in year 1 the data centre hub had one 1 Gbit/s interconnect | <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a>, <a href="../chapters/ch11-connectivity-patterns.md#sec-connectivity-patterns">11</a> |
| Store platform | About 150 of 220 stores in year 2; offline design 4 hours after year 3 | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">9</a> |
| Regional failover | 5 hours 40 minutes in month 14; 1 hour 50 minutes in month 20 | <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a>, <a href="../chapters/ch12-load-balancing.md#sec-traffic-management">12</a>, <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> |
| Zone incident | Month 17; card payments failed for 38 minutes | <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">15</a> |
| Mesh | 38 services in strict mutual TLS by month 24 | <a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">14</a> |
| Peak week, year 3 | Checkout 620 ms at the 95th percentile; 2 % of payments failed for 25 minutes on Black Friday | <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">17</a> |
| Transfer charges | About EUR 41,000 to about EUR 19,000 a month | <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-aware-design">18</a> |
| Rebuild exercises | 34 hours in month 27; 22 hours in month 33 | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> |
| Platform agent | Six designed actions; about 30 % of night-time cluster alerts handled | <a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a> |
| Last virtual machines | Removed in month 34; about EUR 2,300 a month saved | <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">23</a> |



<a id="sec_a_5"></a>

## A.5 Index of Cases by Chapter

<a id="tbl-a-5"></a>



Table A.5: Worked examples and their failures by chapter

| Chapter | Worked example | Failure |
|:---|:---|:---|
| <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a> | The infrastructure design of the new order platform | Customer sign-in depended on an identity service in one region |
| <a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">2</a> | Requirements for the store edge platform | No latency target for handheld stock lookups |
| <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">3</a> | Rebuilding search on managed services | The December reindex hit an instance quota |
| <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">4</a> | Reviewing the checkout platform | A query growth rated medium slowed checkout in December |
| <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a> | Choosing compute for six workloads | Spot capacity ran short for nightly analytics |
| <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">6</a> | One cluster per team or one per environment | A job without resource requests evicted checkout pods |
| <a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-storage-and-state">7</a> | Moving the pricing database to a managed service | Promotions started an hour early in two countries in rehearsal |
| <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">8</a> | An isolated runtime for the store operations agent | A shared ticket token reached stores outside the pilot |
| <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">9</a> | Running the store platform when the WAN is down | Handheld sessions expired after 1 hour 10 minutes |
| <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a> | A network for the order platform in two regions | Pods ran out of routable addresses at 75 % of planned peak |
| <a href="../chapters/ch11-connectivity-patterns.md#sec-connectivity-patterns">11</a> | Private access to model endpoints | The model DNS zone was linked in one region only |
| <a href="../chapters/ch12-load-balancing.md#sec-traffic-management">12</a> | Shifting checkout traffic between regions | Moving all traffic at once overloaded the standby cluster |
| <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-edge-delivery">13</a> | Serving product images to nine countries | Tracking tags in the cache key cut the hit ratio to 61 % |
| <a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">14</a> | Introducing a mesh without stopping delivery | Strict mode broke a monthly export from outside the mesh |
| <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">15</a> | Finding the single zone in a multi-zone design | Payment egress used a NAT gateway in one zone |
| <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> | Rebuilding accounts and clusters after an attack | Manifests pointed to the production registry |
| <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">17</a> | Peak week capacity for the web shop | NAT ports ran out on Black Friday |
| <a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-aware-design">18</a> | A design that halved transfer charges | Zone-aware routing overloaded one zone |
| <a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a> | Least privilege for a platform with agents | An agent in a human group deleted a network policy |
| <a href="../chapters/ch20-migrating-workloads.md#sec-workload-migration">20</a> | Cutting over replenishment at night | Warehouse jobs kept writing to the old database |
| <a href="../chapters/ch21-multi-cloud-and-portable.md#sec-portable-solutions">21</a> | Running one analytics workload in a second cloud | The job read six terabytes from the primary provider |
| <a href="../chapters/ch22-documenting-infrastructure.md#sec-documenting-infrastructure">22</a> | One source for the network diagram | The first generated diagram had 1,800 elements |
| <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">23</a> | Retiring the last virtual machines of the web shop | A carrier’s firewall allowed only the old address |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Solution Infrastructure Artifact Templates](appendix-b-artifact-templates.md) →
