← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Cloud and Network Architecture Foundations](../chapters/ch01-cloud-and-network-architecture-foundations.md) →

<a id="sec_the_cloud_and_network_architect_role"></a>

# The Cloud and Network Architect Role

Cloud and network architects are often described by the services they know: a provider’s catalogue, a cluster distribution, a firewall brand. The services matter less than the decisions behind them. The work is deciding, with the solution’s team, where each part of a solution runs, how its parts connect, how it fails and what it costs. Then it is proving those decisions with tests and keeping them true as the solution changes.

This section describes what the role decides, how it works with others and what it takes. It does not describe a job title. In small organizations, a solution architect or a senior platform engineer carries the role. In large ones, cloud architects and network architects share it for each major solution.

<a id="B_sec_responsibilities_and_ac_ff068eee19"></a>

## Responsibilities and Accountabilities

<div class="rc2-list-group">

1.  **Requirements.** Turn business needs into measurable infrastructure requirements and quality targets (Chapters <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a> and <a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">2</a>).
2.  **Building blocks.** Choose service models, compute, platforms and storage for each workload, within the enterprise’s placement rules (Chapters <a href="../chapters/ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">3</a>, <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a>–7).
3.  **References.** Apply reference designs and well-architected reviews, and propose new references where they are missing (<a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>).
4.  **AI and edge.** Design infrastructure for models, agents and sites that must work offline (Chapters <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">8</a> and <a href="../chapters/ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">9</a>).
5.  **Networks.** Design the solution’s networks, connectivity, traffic paths, edge delivery and service networking (Chapters <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a>–<a href="../chapters/ch14-service-to-service-networking.md#sec-service-networking">14</a>).
6.  **Quality attributes.** Design and prove availability, recovery, capacity, cost and security (Chapters <a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">15</a>–<a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a>).
7.  **Transition.** Plan migrations, portability, documentation and the evolution of the solution (Chapters <a href="../chapters/ch20-migrating-workloads.md#sec-workload-migration">20</a>–<a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">23</a>).

</div>

The cloud and network architect is accountable for the reasons behind each significant infrastructure decision of a solution, and for recording them. The solution’s team is accountable for building and running it. The platform team is accountable for the shared platforms. Security is accountable for the acceptance of risks. None of these can be delegated to a provider’s solution architect.

<a id="B_sec_what_the_role_decides_a_c7bbe5f1f6"></a>

## What the Role Decides and What It Does Not

<a id="tbl-0-7"></a>



Table 0.7: What the cloud and network architect decides, and with whom

| Question | The cloud and network architect | Others |
|:---|:---|:---|
| Which compute model does each component use? | Decides within the approved platforms | Platform team runs the platforms; enterprise sets the list |
| How many zones and regions, and which recovery topology? | Designs to the tier | Enterprise sets tiers; service owner accepts the cost |
| Which network paths and entry points exist? | Designs them | Network team builds hubs; security approves exposure |
| How is traffic moved between regions? | Designs the path and the runbook | Operations runs it; service owner decides when |
| Which roles and permissions do workloads and agents get? | Designs roles and actions | Security approves; platform enforces guardrails |
| Which provider is used? | Applies the placement rules | The enterprise strategy decides |
| How are modules and clusters built? | Reviews against the design | Engineers build and run them |



<a id="B_sec_working_with_other_peop_ad85381be0"></a>

## Working with Other People

<a id="tbl-0-8"></a>



Table 0.8: Typical allocation of activities (R responsible, A accountable, C consulted, I informed)

| Activity | Cloud and network architect | Solution team | Platform and network teams | Security and resilience |
|:---|:---|:---|:---|:---|
| Infrastructure requirements | A/R | C | C | C |
| Solution infrastructure design | A/R | C | C | C |
| Network design and entry points | R | C | A | C |
| Recovery design and tests | R | C | C | A |
| Cost estimates and unit costs | R | A | C | I |
| Identity and permissions design | R | C | C | A |
| Migration and cutover plan | R | A | C | C |



**Service owners** want availability, speed and cost they can explain. They rarely want to hear about zones or routes. The architect translates their goals into targets and tells them honestly what each target costs.

**Solution teams** build and run what the design decides. They need designs that fit their skills, clear reasons and fast answers. The architect protects them from designs that only a provider’s specialist could operate.

**Platform and network teams** run the shared clusters, hubs and edges. They need early warning of large demands and designs that use the standard patterns. Their constraints, such as address ranges and quotas, belong in the design from the start.

**Security and resilience teams**, described in the *Security Architecture Handbook*, test the design against threats and failures. Their findings are the most valuable criticism the role receives.

**Cloud strategists**, described in the *Enterprise Cloud Strategy Handbook*, set the providers, placement rules, landing zones and tiers. The architect applies them and returns what they did not foresee.

<a id="B_sec_competencies_and_career_1f563e1548"></a>

## Competencies and Career Paths

- **Breadth.** Knowing compute, storage, networks, identity and data well enough to see how they fail together.
- **Networks.** Following a packet from a user to a database and back, through names, caches, balancers, gateways and policies.
- **Failure thinking.** Asking what happens when each component, zone, region or dependency fails.
- **Numbers.** Turning business volumes into load models, availability estimates and unit costs.
- **Economics.** Reading a price list and seeing the transfer charges behind a design.
- **Writing.** Stating a design in a few views and decision records that reviewers can check.
- **Scepticism about diagrams.** Checking the accounts, flows and tests behind every box.

<a id="tbl-0-9"></a>



Table 0.9: Paths into the role

| Origin | Brings | Usually needs to develop |
|:---|:---|:---|
| Cloud or platform engineering | Services, automation, Kubernetes | Networks, failure analysis, cost |
| Network engineering | Routing, security, troubleshooting | Cloud services, platforms, application needs |
| Software development | Application design, APIs | Infrastructure limits, recovery, networks |
| Site reliability engineering | Operations, observability, incidents | Design trade-offs, cost, migration |
| Solution architecture | Requirements, stakeholders | Depth in infrastructure and networks |



<a id="B_sec_anti_patterns_manuscrip_7fd4a5d55c"></a>

## Anti-Patterns

- **The catalogue reader.** Chooses services from the provider’s newest announcements instead of the solution’s needs.
- **The diagram architect.** Draws a design and never checks it against the accounts or the tests.
- **The zone counter.** Declares a solution resilient because it runs in three zones, without tracing its dependencies.
- **The network afterthought.** Designs compute and data, and discovers addresses, DNS and egress during the load test.
- **The gold plater.** Designs active-active across providers for a service that tolerates hours of downtime.
- **The permissive friend.** Grants broad roles to pipelines, teams and agents to save time.
- **The architect who leaves at go-live.** Never sees the first failover, the first peak or the first bill.

The role is rewarding because its decisions are tested quickly. A design meets its first peak, failover or bill within months. It is demanding for the same reason.

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Cloud and Network Architecture Foundations](../chapters/ch01-cloud-and-network-architecture-foundations.md) →
