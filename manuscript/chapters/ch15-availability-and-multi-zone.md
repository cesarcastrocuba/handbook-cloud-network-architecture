← [14. Service-to-Service Networking](ch14-service-to-service-networking.md) · [Contents](../../README.md) · [16. Disaster Recovery and Multi-Region Architecture](ch16-disaster-recovery-and-multi-region.md) →

<a id="sec-availability-design"></a>

# 15. Availability and Multi-Zone Design

Availability is designed, not bought. A solution in three zones can still fail when one zone fails, if one component, route or dependency lives in only one of them. This chapter describes failure domains and redundancy patterns. It covers hidden dependencies, health checks and self-healing, and how to calculate expected availability. It closes with the retailer’s search for the single zone inside a multi-zone design.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution must meet an availability target and nobody has checked whether the design can.
> - A zone incident at the provider caused an outage in a solution described as multi-zone.
> - Designs list redundant components but nobody has tested what happens when one fails.
> - Shared services such as DNS, identity and egress are assumed to be always available.
> - Teams want to know whether a higher availability target is worth its cost.

> [!TIP]
>
> ### Key Takeaway
>
> Availability is the product of every component and dependency in the request path. Each one is placed across failure domains with enough capacity left when one domain fails. Hidden single points are found by walking the path, tracing dependencies and testing failures, not by reading diagrams. Health checks and self-healing replace failed parts automatically. The availability target, the calculation and the tests agree with each other.

<a id="sec-failure-domains"></a>

## 15.1 Failure Domains

Every component fails eventually. This section describes the boundaries within which failures spread. <a href="#fig-15-1">Figure 15.1</a> nests the failure domains from instance to provider.



<a id="fig-15-1"></a>

![Failure domains nested from instance to provider](../../assets/diagrams/rendered/ch15-domains.png)

*Figure 15.1: Failure domains nested from instance to provider*



<a id="sec_15_1_1"></a>

### 15.1.1 Failure Domains

**Definition.** A <span data-term="failure-domain">failure domain</span> is a set of components that can fail together because they share a cause, such as power, software or an operator.

**Purpose.** It shows how far a single failure can spread.

**What it includes.** Instances, hosts and racks. Zones within a region. Regions. Providers. Shared software, such as a cluster’s control plane or a deployment pipeline. Shared people and processes. Shared configuration.

**Why it is needed.** Spreading components across failure domains only helps if the domains are truly independent. Two instances on the same host fail together.

<a id="sec_15_1_2"></a>

### 15.1.2 Zones

**Definition.** Zones are the failure domains within a cloud region, each a separate data centre or group with independent power, cooling and network. The term is defined as <span data-term="availability-zone">zone</span>.

**Purpose.** They let a solution survive the loss of one data centre without leaving the region.

**What it includes.** Usually three or more zones per region. Low latency between zones. Charges for traffic between zones in some providers. Zonal services, which live in one zone, and regional services, which span zones.

**Why it is needed.** Zone failures happen several times a year across a large provider. Designs that span zones survive most infrastructure failures at low extra cost.

<a id="sec_15_1_3"></a>

### 15.1.3 Software and Control Plane Domains

**Definition.** Software and control plane domains are failure domains created by shared software, configuration or management systems.

**Purpose.** They expose failures that span all zones at once.

**What it includes.** A cluster control plane shared by all nodes. A bad configuration pushed to every zone. A provider’s control plane outage that stops scaling and changes. A shared deployment pipeline. A certificate that expires everywhere at once.

**Why it is needed.** Multi-zone designs survive data centre failures. They do not survive a bad deployment pushed to every zone. Staged rollouts and change controls address this domain.

<a id="sec_15_1_4"></a>

### 15.1.4 Blast Radius

**Definition.** <span data-term="blast-radius">Blast radius</span> is the share of users, services or data affected when a component fails.

**Purpose.** It guides how to divide a solution so that failures stay small.

**What it includes.** Cells that serve a share of users each. Separate deployments per country or customer group. Bulkheads that isolate resources per function. Limits on changes per step.

**Why it is needed.** A failure that affects 5 % of users is a different incident from one that affects all. Dividing by cells or countries keeps most failures small.

<a id="sec_15_1_5"></a>

### 15.1.5 Choosing Failure Domains per Tier

**Definition.** Choosing failure domains per tier sets which failures each class of solution must survive.

**Purpose.** It ties design effort to business importance.

**What it includes.** Tier 0 and tier 1: survive a zone failure without impact and a region failure with recovery. Tier 2: survive a zone failure with short impact. Tier 3: survive instance failures; recover from backups. Tiers set by the enterprise strategy (the *Enterprise Cloud Strategy Handbook*, <a href="ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a> (Infrastructure Resilience Strategy)).

**Why it is needed.** Not every solution needs three zones and two regions. Tiers stop teams from over-building small services and under-building important ones.

**Example.** The order platform was tier 1: three zones in the primary region and recovery in the second EU region within four hours.

> [!WARNING]
>
> ### Common Pitfall
>
> The global configuration push. A team spreads its service across three zones and deploys a broken configuration to all three in one step. The service fails everywhere at once. Roll changes out zone by zone.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide which failure domains a tier 2 solution must survive.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Zone failure with short impact | Most tier 2 solutions | Moderate cost; brief disruption |
> | Zone failure without impact | Tier 2 with strong customer exposure | Higher cost; closer to tier 1 |
> | Instance failure only, recovery from backup | Internal tools | Cheapest; hours of downtime |

<a id="sec-redundancy-patterns"></a>

## 15.2 Redundancy Patterns

Redundancy keeps a solution running when parts fail. This section describes the main patterns and their costs. <a href="#fig-15-2">Figure 15.2</a> compares active-active, active-standby and spare capacity per zone.



<a id="fig-15-2"></a>

![Redundancy patterns: active-active across zones, active-standby, and spare capacity per zone](../../assets/diagrams/rendered/ch15-redundancy.png)

*Figure 15.2: Redundancy patterns: active-active across zones, active-standby, and spare capacity per zone*



<a id="sec_15_2_1"></a>

### 15.2.1 Active-Active Across Zones

**Definition.** Active-active across zones runs instances in every zone at once, each serving traffic.

**Purpose.** It survives the loss of a zone with no failover step.

**What it includes.** Instances in each zone behind a regional balancer. Stateless services or state replicated across zones. Capacity per zone sized for the loss of one zone. Health checks that remove a failed zone’s instances.

**Why it is needed.** Active-active is the default for stateless services. Its cost is the spare capacity needed in each zone.

<a id="sec_15_2_2"></a>

### 15.2.2 Active-Standby

**Definition.** Active-standby runs one active instance and one or more standbys that take over when the active fails.

**Purpose.** It provides redundancy for components that cannot run active in several places.

**What it includes.** A primary in one zone and a standby in another. Synchronous replication for no data loss. Automatic failover with a known duration. Clients that reconnect after failover.

**Why it is needed.** Databases often use active-standby. The failover takes minutes, so the solution must tolerate a short pause in writes.

<a id="sec_15_2_3"></a>

### 15.2.3 Capacity for the Loss of a Zone

**Definition.** Capacity for the loss of a zone is the spare capacity needed so that the surviving zones can carry the full load.

**Purpose.** It ensures redundancy works under load.

**What it includes.** With three zones, each zone sized for half the peak load. Autoscaling limits and quotas that allow the surviving zones to grow. Reservations for capacity that may be scarce. Tests at peak load with one zone removed.

**Why it is needed.** Three zones at 50 % utilization each can lose one. Three zones at 80 % each cannot. Spare capacity is the price of multi-zone availability.

<a id="sec_15_2_4"></a>

### 15.2.4 Static Stability

**Definition.** Static stability means a solution keeps working during a failure without needing to make changes, such as launching instances or updating configuration.

**Purpose.** It avoids depending on control planes that may be impaired during the same incident.

**What it includes.** Capacity already running in surviving zones. No dependency on scaling during failure. Data cached or replicated in advance. Failover decisions that need no control plane calls.

**Why it is needed.** During large incidents, provider control planes are often slow or unavailable. A design that needs to launch instances to recover may not be able to.

<a id="sec_15_2_5"></a>

### 15.2.5 Degraded Modes

**Definition.** Degraded modes are reduced ways of working that a solution offers when parts fail.

**Purpose.** They keep the most important functions running.

**What it includes.** Checkout without recommendations. Catalogue from cache when search fails. Orders accepted and confirmed later. Stores working offline (<a href="ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">Chapter 9</a>). Clear signals to users.

**Why it is needed.** Full redundancy for every function is expensive. Degraded modes protect the functions that matter for less.

**Example.** The order platform’s services ran active-active in three zones, sized so two zones could carry the December peak. The database ran active-standby across zones with failover in two to four minutes.

> [!WARNING]
>
> ### Common Pitfall
>
> Redundant at 80 %. A service runs in three zones, each at 80 % of capacity during the peak. One zone fails; the other two overload and fail as well. Size each zone for the loss of one.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how much spare capacity a tier 1 service keeps for the loss of a zone.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Enough for full peak load in surviving zones | Tier 1 with revenue impact | Survives at peak; cost of idle capacity |
> | Enough for normal load; degraded mode at peak | Tier 1 with acceptable degradation | Cheaper; reduced service during rare peak failures |
> | Rely on autoscaling | Tier 2 and below | Cheapest; depends on control plane and quotas |

<a id="sec-hidden-dependencies"></a>

## 15.3 Hidden Dependencies

Diagrams show the components teams think about. This section describes the ones they forget. <a href="#fig-15-3">Figure 15.3</a> shows the hidden dependencies behind a multi-zone service.



<a id="fig-15-3"></a>

![Hidden dependencies behind a multi-zone service](../../assets/diagrams/rendered/ch15-hidden.png)

*Figure 15.3: Hidden dependencies behind a multi-zone service*



<a id="sec_15_3_1"></a>

### 15.3.1 Hidden Dependencies

**Definition.** Hidden dependencies are components a solution needs to work that are not shown in its design or not treated as part of it.

**Purpose.** Finding them prevents outages that diagrams do not predict.

**What it includes.** Shared services: DNS, identity, key management, certificate authorities. Network components: NAT gateways, egress firewalls, transit hubs. Configuration and secret stores. Third-party services. Licence servers.

**Why it is needed.** Most outages in well-designed systems come from dependencies nobody listed. Every dependency needs the same failure analysis as the solution’s own components.

<a id="sec_15_3_2"></a>

### 15.3.2 Zonal Resources in Regional Designs

**Definition.** Zonal resources in regional designs are resources that live in one zone inside a solution meant to span several.

**Purpose.** They are the most common hidden single points of failure.

**What it includes.** NAT gateways and egress appliances deployed in one zone. Single-node caches. Volumes attached in one zone. Virtual machines for batch or administration. Firewalls with one active instance.

**Why it is needed.** Provider services differ in whether they are zonal or regional. A design must check each resource, not assume.

<a id="sec_15_3_3"></a>

### 15.3.3 Shared Platform Dependencies

**Definition.** Shared platform dependencies are services run by platform teams that many solutions use.

**Purpose.** They concentrate risk across solutions.

**What it includes.** Identity providers, container registries, secrets stores, observability pipelines, deployment tools. Their tiers and failure modes. Caching that lets solutions work for a time without them. Agreements on availability.

**Why it is needed.** A registry outage stops every cluster from starting new pods. Solutions should be able to keep running, if not change, while a shared platform service is down.

<a id="sec_15_3_4"></a>

### 15.3.4 Third-Party Dependencies

**Definition.** Third-party dependencies are external services in the request path, such as payment providers, model providers and SaaS.

**Purpose.** They can fail independently of the solution’s own infrastructure.

**What it includes.** Availability commitments and real history. Fallbacks, such as a second provider or an offline mode. Timeouts and circuit breakers. Contacts and status pages. Contract terms.

**Why it is needed.** A payment provider at 99.95 % sets a ceiling on checkout availability. A fallback or a degraded mode raises it.

<a id="sec_15_3_5"></a>

### 15.3.5 Tracing Dependencies

**Definition.** Tracing dependencies is the systematic discovery of what a solution needs, by walking the request path, reading configuration and observing traffic.

**Purpose.** It makes hidden dependencies visible.

**What it includes.** Walks through each request path with each team. Flow logs and traces (Chapter 14). Configuration and infrastructure code reviews. Tests that disable each dependency. A dependency list in the design.

**Why it is needed.** Teams know their services, not the path below them. Walking the path with network, platform and security engineers finds what teams miss.

**Example.** The order platform’s first design review listed 14 dependencies. A trace of flows and configuration found 22, including the NAT gateways and the registry.

> [!WARNING]
>
> ### Common Pitfall
>
> The identity service in one region. A solution spans two regions, but the identity service it relies on runs only in the first. When the first region fails, users cannot log in to the second. Treat identity as part of the recovery design.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a solution handles a shared platform service being unavailable.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep running with cached data and no changes | Most solutions | Survives outages; no deployments meanwhile |
> | Fail over to a second instance of the shared service | Tier 0 and tier 1 dependencies | High availability; cost of the second instance |
> | Accept the outage | Low-tier solutions | Simple; downtime with the dependency |

*Developed as a case:* [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html).

<a id="sec-health-and-self-healing"></a>

## 15.4 Health Checks and Self-Healing

Platforms replace failed parts automatically when they can see the failures. This section describes how solutions use that. <a href="#fig-15-4">Figure 15.4</a> shows the loop that detects, removes, replaces and returns an instance.



<a id="fig-15-4"></a>

![Self-healing loop: detect, remove from traffic, replace, return](../../assets/diagrams/rendered/ch15-healing.png)

*Figure 15.4: Self-healing loop: detect, remove from traffic, replace, return*



<a id="sec_15_4_1"></a>

### 15.4.1 Liveness and Readiness

**Definition.** Liveness and readiness checks tell the platform whether an instance is running and whether it can serve traffic.

**Purpose.** They let the platform restart stuck instances and route around unready ones.

**What it includes.** Liveness checks that detect deadlocks and restart. Readiness checks that remove instances from traffic while they start or recover. Start-up checks for slow starts. Timeouts and thresholds set from real behaviour.

**Why it is needed.** A liveness check that tests dependencies restarts every instance when a dependency fails, making the outage worse. Liveness checks test the process; readiness checks test what the instance needs.

<a id="sec_15_4_2"></a>

### 15.4.2 Automatic Replacement

**Definition.** Automatic replacement creates new instances or nodes when old ones fail.

**Purpose.** It restores capacity without operators.

**What it includes.** Instance groups and node pools with minimum sizes. Replacement on failed health checks. Spreading across zones on replacement. Limits on replacement rate. Capacity reservations where capacity is scarce.

**Why it is needed.** Automatic replacement turns most instance failures into non-events. It depends on capacity and quotas being available in the surviving zones.

<a id="sec_15_4_3"></a>

### 15.4.3 Circuit Breakers and Timeouts

**Definition.** Circuit breakers stop calls to a failing dependency for a time, and timeouts limit how long a caller waits.

**Purpose.** They stop failures from spreading through call chains.

**What it includes.** Timeouts on every call. Circuit breakers that open after errors and test periodically. Fallbacks when circuits are open. Metrics on open circuits. The patterns are described in <span data-source="nygard-2018-release-it-design">Release It!</span>.

**Why it is needed.** Without timeouts, a slow dependency ties up every caller’s threads. With them, callers fail fast and recover when the dependency does.

<a id="sec_15_4_4"></a>

### 15.4.4 Failure Testing

**Definition.** Failure testing deliberately removes components to check that the solution behaves as designed.

**Purpose.** It replaces assumptions about redundancy with evidence.

**What it includes.** Instance and node termination. Zone isolation in test and, carefully, production. Dependency outages. Game days with operators. Tools that inject failures. The practice of chaos engineering is described in <span data-source="rosenthal-2020-chaos-engineering-system">Chaos Engineering</span>.

**Why it is needed.** Redundancy that has never been tested fails in surprising ways. Regular tests find the surprises in daylight.

<a id="sec_15_4_5"></a>

### 15.4.5 Runbooks for What Automation Cannot Do

**Definition.** Runbooks for what automation cannot do describe the human steps in failures beyond self-healing.

**Purpose.** They make rare failures manageable.

**What it includes.** Steps for zone and region failures. Decision points and who decides. Commands rather than prose. Links to dashboards. Updates after each test (<a href="ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a>).

**Why it is needed.** Self-healing handles common failures. Rare failures need people, and people need runbooks that work under stress.

<a id="tbl-15-1"></a>



Table 15.1: Market examples of failure injection services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Failure injection services | <span data-product="aws-fault-injection-service">AWS Fault Injection Service</span>, <span data-product="azure-chaos-studio">Azure Chaos Studio</span>, <span data-product="chaos-mesh">Chaos Mesh</span>, <span data-product="litmuschaos">LitmusChaos</span> | Targets supported, safety controls and integration with clusters and cloud services differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** From year 2 the order platform ran a zone isolation game day each quarter in staging. In production it ran twice a year, outside peak season.

> [!WARNING]
>
> ### Common Pitfall
>
> The liveness check that tested the database. Every pod’s liveness check queries the database. During a two-minute database failover, the platform restarts every pod, and recovery takes twenty minutes instead of two. Keep liveness checks local.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where zone failure tests run.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Staging regularly, production in planned windows | Tier 1 solutions | Real evidence; planning and risk control |
> | Staging only | Tier 2 solutions | Safer; misses production differences |
> | Not tested | Low tiers | No effort; untested assumptions |

*Developed as a case:* [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html).

<a id="sec-availability-calculations"></a>

## 15.5 Availability Calculations

Availability targets need numbers behind them. This section describes how to estimate what a design can achieve. <a href="#fig-15-5">Figure 15.5</a> multiplies the availability of the checkout components in series.



<a id="fig-15-5"></a>

![Availability of a request path: components in series multiply, so checkout reaches only about 99.83 %](../../assets/diagrams/rendered/ch15-calc.png)

*Figure 15.5: Availability of a request path: components in series multiply, so checkout reaches only about 99.83 %*



<a id="sec_15_5_1"></a>

### 15.5.1 Availability Targets

**Definition.** An availability target is the share of time a service must be usable, measured over a period.

**Purpose.** It sets the design effort and the cost of the solution.

**What it includes.** Targets per month or quarter. The allowed downtime: 99.9 % per month allows about 43 minutes, 99.99 % about four. Definitions of usable, per function. Exclusions, such as planned maintenance. Targets derived from business impact (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>).

**Why it is needed.** Each additional nine costs much more than the last. Targets should follow what the business loses per minute, not what sounds good.

<a id="sec_15_5_2"></a>

### 15.5.2 Serial Availability

**Definition.** Serial availability is the availability of a path in which every component must work; it is the product of the components’ availabilities.

**Purpose.** It shows how dependencies lower the whole.

**What it includes.** Each component in the request path. Its expected availability, from provider commitments or history. Multiplication along the path. Shared dependencies counted once.

**Why it is needed.** Five components at 99.95 % each give about 99.75 %. A path with many dependencies cannot reach a high target without redundancy or fallbacks.

<a id="sec_15_5_3"></a>

### 15.5.3 Parallel Availability

**Definition.** Parallel availability is the availability of redundant components, any one of which can do the work.

**Purpose.** It shows how redundancy raises availability.

**What it includes.** Independent failure assumptions. Combined availability: one minus the product of the failure probabilities. Failover time that reduces the benefit. Shared causes that break independence.

**Why it is needed.** Two independent components at 99 % give 99.99 % together. If they share a failure domain, they give much less.

<a id="sec_15_5_4"></a>

### 15.5.4 Provider Commitments and Real History

**Definition.** Provider commitments and real history are the two sources for component availability figures.

**Purpose.** They keep calculations honest.

**What it includes.** Service level agreements, which define credits rather than guarantees. Status history from providers. The enterprise’s own incident records. Measurements from synthetic tests.

**Why it is needed.** A service level agreement of 99.99 % means credits below that level, not a promise. Real history is often better and sometimes worse.

<a id="sec_15_5_5"></a>

### 15.5.5 Error Budgets

**Definition.** An <span data-term="error-budget">error budget</span> is the amount of unavailability a target allows in a period, used to balance reliability and change.

**Purpose.** It turns the target into a shared rule for teams.

**What it includes.** Budget derived from the target. Tracking of spent budget from incidents and degradations. Rules when the budget is spent, such as slowing releases. Reviews of large spends.

**Why it is needed.** Error budgets connect availability targets to daily decisions. The *Solutions Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_ch_14) (Observability, Reliability and SRE), describes them in operations.

**Example.** The checkout path’s serial estimate was about 99.83 %, below its 99.9 % target. A second payment route and catalogue from cache raised the estimate above the target.

> [!WARNING]
>
> ### Common Pitfall
>
> The target nobody calculated. A solution promises 99.99 % to the business. Its request path has six dependencies at 99.95 %, and the design cannot reach 99.9 %. Calculate before committing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a path that misses its availability target is fixed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Add redundancy or fallbacks for the weakest dependencies | The target reflects real business impact | Meets the target; extra design and cost |
> | Lower the target with the business | The target was not based on impact | Honest target; renegotiation |
> | Accept the gap and monitor | Short-term, with an end date | No cost now; risk of missed targets |

*Developed as a case:* [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html).

<a id="sec-single-zone-in-multi-zone"></a>

## 15.6 Worked Example — Finding the Single Zone in a Multi-Zone Design

**Context and constraints.** In month 17, a zone in the primary region suffered a power problem for about two hours. The order platform ran in three zones and was expected to carry on without impact. Instead, card payments failed for 38 minutes.

**Approach.** The architect led a dependency trace of the checkout path with the platform, network and service teams.

<a id="tbl-15-2"></a>



Table 15.2: Dependencies found in the retailer’s checkout path

| Dependency | Placement found | Finding |
|:---|:---|:---|
| Payment provider egress | NAT gateway in zone A only | Single zone |
| Session cache | Managed cache, one node in zone A | Single zone |
| Batch scheduler | One virtual machine in zone B | Single zone, not in checkout path |
| Database | Standby in another zone | Redundant |
| Container registry | Regional service | Redundant |
| DNS resolvers | Resolvers in every zone | Redundant |



**Decisions.** Each zone got its own NAT gateway and route. The cache gained replicas in all three zones. The batch scheduler moved to a managed service. <a href="#fig-15-6">Figure 15.6</a> shows the single zone hidden in the payment egress path and its fix.



<a id="fig-15-6"></a>

![Single zone in a multi-zone design. Dashed arrows: the payment egress path and its fix](../../assets/diagrams/rendered/ch15-single.png)

*Figure 15.6: Single zone in a multi-zone design. Dashed arrows: the payment egress path and its fix*



**Failure scenario.** During the zone incident, the checkout services in zones B and C kept running. All their calls to the payment provider went through the NAT gateway in zone A, which was down. Operators changed the routes by hand after 38 minutes. The single cache node was replaced in another zone, logging out customers who were shopping.

**Outcome.** The fixes were in place by month 19, and the zone isolation game day began the following quarter. Its first run found one more zonal resource, a log forwarder, which was also fixed. In the year 3 zone incident, the order platform carried on without customer impact.

> [!NOTE]
>
> ### Review Checklist — Availability and Multi-Zone Design
>
> - □ Each solution’s tier states which failure domains it must survive.
> - □ Every component in the request path is checked for zonal or regional placement.
> - □ Surviving zones can carry peak load without launching new capacity.
> - □ Dependencies are traced from flows and configuration, not only from diagrams.
> - □ Shared platform outages leave solutions running, if not changing.
> - □ Liveness checks test the process; readiness checks test what the instance needs.
> - □ Availability targets are backed by a calculation that includes every dependency.
> - □ Zone failure tests run regularly, and their findings are fixed.

*Developed as a case:* [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html).

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- Availability is the product of every component and dependency in the path, not only the ones in the diagram.
- Multi-zone designs need spare capacity in surviving zones and no single-zone resources.
- Hidden dependencies, such as egress, caches, DNS and identity, cause most outages in well-designed systems.
- Self-healing and circuit breakers handle common failures; runbooks and tests handle rare ones.
- Calculate expected availability before committing to a target, and test it after.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  Which resources in your most important solution live in only one zone?
2.  Could your surviving zones carry your peak load today?
3.  Which shared services would stop your solutions if they failed?
4.  What does your solution’s availability calculation say, and does it match its target?
5.  When did you last remove a zone and watch what happened?

<a id="sec_15_8"></a>

## 15.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_ch_14) (Observability, Reliability and SRE): reliability targets and error budgets.
- *Security Architecture Handbook*, [Chapter 21](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture) (Cyber Resilience Architecture): resilience against attacks.
- <span data-source="nygard-2018-release-it-design">Release It!</span>: stability patterns.
- <span data-source="rosenthal-2020-chaos-engineering-system">Chaos Engineering</span>: failure testing in practice.

---

← [14. Service-to-Service Networking](ch14-service-to-service-networking.md) · [Contents](../../README.md) · [16. Disaster Recovery and Multi-Region Architecture](ch16-disaster-recovery-and-multi-region.md) →
