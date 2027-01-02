← [Appendix B — Solution Infrastructure Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — Solution Infrastructure Review Checklist](appendix-d-review-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix collects the models that the chapters use, in compact form. Each model is a way of looking at a solution’s infrastructure that has proved useful in decisions. None is a standard. Adapt the names to the enterprise, but keep the distinctions, because each distinction prevents a known mistake.

<a id="sec_c_1"></a>

## C.1 A Metamodel for Solution Infrastructure

<a id="tbl-c-1"></a>



Table C.1: Metamodel for solution infrastructure

| Element | Definition | Related to |
|:---|:---|:---|
| Solution | A system that serves a business purpose | Components, requirements, owner |
| Component | A deployable part of a solution | Platform, data store, network |
| Platform | A shared runtime, such as a cluster or a serverless service | Components, guardrails |
| Data store | A database, volume, bucket, queue or index | Replication, backup, keys |
| Network | A virtual network, subnet, segment or fabric | Ranges, routes, policies |
| Entry point | A designed place where traffic enters | Protection, owner |
| Identity | A person group, workload or agent | Roles, actions |
| Failure domain | A set of things that fail together | Redundancy, tests |
| Decision record | The reasons behind a design choice | All elements |



<a id="sec_c_2"></a>

## C.2 Compute Models

<a id="tbl-c-2"></a>



Table C.2: Compute models and their fit

| Model | Fits best | Main risk | Chapter |
|:---|:---|:---|:---|
| Virtual machines | Licences, special software, steady load | Patching, low utilization | <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a> |
| Kubernetes | Many services, shared platform, portability | Operating effort | <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a>, <a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">6</a> |
| Serverless containers | Small web services, variable load | Limits, cold starts | <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a> |
| Functions | Events and glue at low volume | Cost at high steady load | <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a> |
| Sandboxes and microVMs | Untrusted or agent-generated code | Integration effort | <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a>, <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">8</a> |
| Edge nodes | Work that must continue offline | Fleet management | <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">9</a> |



<a id="sec_c_3"></a>

## C.3 Recovery Topologies

<a id="tbl-c-3"></a>



Table C.3: Recovery topologies

| Topology | Recovery time | Cost | Chapter |
|:---|:---|:---|:---|
| Backup and restore | Hours to a day | Lowest | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> |
| Pilot light | A few hours | Low | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> |
| Warm standby | Under one or two hours | Moderate | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> |
| Active-active | Minutes or none | Highest | <a href="../chapters/ch12-load-balancing.md#sec-traffic-management">12</a>, <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> |
| Rebuild from vault | About a day | Low when idle | <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a> |



<a id="sec_c_4"></a>

## C.4 The Traffic Path

<a id="tbl-c-4"></a>



Table C.4: Layers of the traffic path

| Layer | Job | Chapter |
|:---|:---|:---|
| DNS | Finds the entry | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-edge-delivery">13</a> |
| Edge: CDN, web firewall, DDoS | Caches, filters, absorbs | <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-edge-delivery">13</a> |
| Global entry | Chooses the region | <a href="../chapters/ch12-load-balancing.md#sec-traffic-management">12</a> |
| Regional balancer | Spreads across zones | <a href="../chapters/ch12-load-balancing.md#sec-traffic-management">12</a> |
| API gateway | Manages consumers | <a href="../chapters/ch12-load-balancing.md#sec-traffic-management">12</a> |
| Cluster gateway | Routes to services | <a href="../chapters/ch12-load-balancing.md#sec-traffic-management">12</a> |
| Mesh or network policies | Secures service-to-service calls | <a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">14</a> |



<a id="sec_c_5"></a>

## C.5 Seams with the Sibling Books

<a id="tbl-c-5"></a>



Table C.5: Where the three books of the series meet

| Topic | Enterprise Cloud Strategy Handbook | This book | Infrastructure Engineering Handbook |
|:---|:---|:---|:---|
| Providers and placement | Chooses providers, sets placement rules | Applies them per component | Builds accounts and resources |
| Landing zones | Designs the hierarchy and guardrails | Designs within them, asks for exceptions | Builds them as code |
| Networks | Sets hubs, interconnects, addressing standards | Designs the solution’s networks and paths | Configures and monitors them |
| Kubernetes | Sets the platform direction | Designs clusters and their use | Builds and operates clusters |
| Resilience | Sets tiers and the vault | Designs and tests recovery per solution | Automates backups and rebuilds |
| Cost | Commitments and showback | Unit costs and cost drivers | Tagging and cost checks in pipelines |
| Security | Organization identity and guardrails | Roles, exposure, keys and agent actions | Secrets, hardening and policy as code |

---

← [Appendix B — Solution Infrastructure Artifact Templates](appendix-b-artifact-templates.md) · [Contents](../../README.md) · [Appendix D — Solution Infrastructure Review Checklist](appendix-d-review-checklist.md) →
