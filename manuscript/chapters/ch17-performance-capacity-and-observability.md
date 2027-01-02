← [16. Disaster Recovery and Multi-Region Architecture](ch16-disaster-recovery-and-multi-region.md) · [Contents](../../README.md) · [18. Cost-Aware Infrastructure Design](ch18-cost-aware-infrastructure.md) →

<a id="sec-performance-capacity"></a>

# 17. Performance, Capacity and Observability

A design that works at average load can fail at peak. Capacity, scaling and network limits decide whether a solution meets its targets on the busiest day of the year. Observability decides whether anyone notices in time. This chapter describes sizing and load models, autoscaling and network latency and throughput. It covers what to measure in infrastructure and where telemetry goes. It closes with the capacity plan for the retailer’s peak week.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution faces a known peak, such as a sale, a season or a launch.
> - Autoscaling is configured but nobody knows how fast it reacts.
> - Response times grow under load and the cause is unclear.
> - Teams collect metrics, logs and traces, and still cannot see where a request spends its time.
> - Telemetry costs grow faster than the solution.

> [!TIP]
>
> ### Key Takeaway
>
> Capacity is planned from a load model of the peak, not from averages, with headroom for failures. Autoscaling covers variation within the day; known peaks are met by scaling in advance. Network limits, such as connection, address and port limits, are part of the capacity plan. Infrastructure is measured by saturation, errors and latency at every layer, and telemetry flows through one pipeline with clear retention and cost.

<a id="sec-sizing-and-load-models"></a>

## 17.1 Sizing and Load Models

Capacity planning starts with how much work a solution must do. This section describes load models and how to size from them. <a href="#fig-17-1">Figure 17.1</a> turns business volumes into infrastructure capacity.



<a id="fig-17-1"></a>

![From business volumes to infrastructure capacity](../../assets/diagrams/rendered/ch17-loadmodel.png)

*Figure 17.1: From business volumes to infrastructure capacity*



<a id="sec_17_1_1"></a>

### 17.1.1 Load Models

**Definition.** A load model translates business volumes, such as orders and visits, into technical load per component.

**Purpose.** It connects capacity to what the business expects.

**What it includes.** Business events and their volumes. Calls, writes and bytes per event per component. Daily and weekly patterns. Peak factors. Growth over the planning period. Mix of event types.

**Why it is needed.** Infrastructure teams think in requests and cores; business teams think in orders and visits. A load model is the translation between them.

<a id="sec_17_1_2"></a>

### 17.1.2 Peaks and Patterns

**Definition.** Peaks and patterns describe how load varies over hours, days and seasons.

**Purpose.** They show the load that capacity must serve, not the average.

**What it includes.** Daily curves with busy hours. Weekly patterns. Seasonal peaks, such as December. Event peaks, such as promotions and launches. Ratios between peak and average.

**Why it is needed.** The retailer’s December peak hour was about four times the yearly average (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>). A design sized for the average fails four times over at peak.

<a id="sec_17_1_3"></a>

### 17.1.3 Headroom

**Definition.** <span data-term="headroom">Headroom</span> is the spare capacity kept above the expected peak.

**Purpose.** It absorbs forecast errors, failures and sudden spikes.

**What it includes.** Capacity for the loss of a zone (<a href="ch15-availability-and-multi-zone.md#sec-availability-design">Chapter 15</a>). Margin for forecast error. Margin for spikes within the peak hour. Margins per component, larger where scaling is slow.

**Why it is needed.** Headroom costs money every hour it is unused. It is cheaper than losing the busiest hour of the year.

<a id="sec_17_1_4"></a>

### 17.1.4 Sizing Components

**Definition.** Sizing components sets the instance types, counts and limits for each part of a solution.

**Purpose.** It turns the load model into a bill of capacity.

**What it includes.** Throughput per instance, measured by load tests. Instance counts per zone. Database sizes and connection limits. Cache sizes. Storage throughput. Quotas and limits for each service (<a href="ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a>).

**Why it is needed.** Vendor figures and estimates are starting points. Throughput per instance comes from load tests of the real solution.

<a id="sec_17_1_5"></a>

### 17.1.5 Load Testing

**Definition.** Load testing applies realistic traffic to a solution to measure its behaviour at and beyond expected load.

**Purpose.** It replaces assumptions about capacity with measurements.

**What it includes.** Traffic mixes from the load model. Ramps to and beyond peak. Tests with one zone removed. Dependencies included or realistically simulated. Measurements per component. Tests in an environment like production.

**Why it is needed.** A load test that stubs external services tests only part of the path. The network, egress and providers are often where limits hide.

**Example.** The order platform’s load model used about 9 service calls and 4 database writes per order (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>). In year 2, Black Friday planning assumed 190,000 orders against a normal day of about 38,000.

> [!WARNING]
>
> ### Common Pitfall
>
> The average-day load test. A team load tests at twice the average and declares the solution ready for December. The December peak hour is four times the average. Test at the peak with headroom.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how capacity for a known yearly peak is planned.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Load model from last year, growth and promotions, tested at peak plus headroom | Tier 1 solutions | Evidence-based; planning effort |
> | Last year’s peak plus a margin | Stable solutions | Simpler; misses changes in mix |
> | Autoscaling without planning | Low tiers | No effort; risk at peak |

*Developed as a case:* [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html).

<a id="sec-autoscaling"></a>

## 17.2 Autoscaling

Autoscaling adds and removes capacity as load changes. This section describes its layers and limits. <a href="#fig-17-2">Figure 17.2</a> stacks pod, node and capacity scaling.



<a id="fig-17-2"></a>

![Autoscaling layers: pods, nodes, and capacity behind them](../../assets/diagrams/rendered/ch17-scaling.png)

*Figure 17.2: Autoscaling layers: pods, nodes, and capacity behind them*



<a id="sec_17_2_1"></a>

### 17.2.1 Autoscaling

**Definition.** <span data-term="autoscaling">Autoscaling</span> adjusts the number or size of instances automatically according to load.

**Purpose.** It matches capacity to demand without operators.

**What it includes.** Pod autoscalers on CPU, memory or custom metrics. Node autoscalers that add and remove nodes. Scaling of instance groups and serverless platforms. Minimum and maximum limits. Cooldown periods.

**Why it is needed.** Autoscaling saves cost at quiet times and absorbs moderate variation. It is not a substitute for planning known peaks.

<a id="sec_17_2_2"></a>

### 17.2.2 Scaling Signals

**Definition.** Scaling signals are the metrics that trigger scaling decisions.

**Purpose.** They decide whether scaling reacts to the right thing.

**What it includes.** CPU and memory for compute-bound services. Requests per second or concurrency for web services. Queue depth for workers. Latency targets. Scheduled signals for known patterns.

**Why it is needed.** CPU is a poor signal for services that wait on databases or networks. Requests or queue depth often react better.

<a id="sec_17_2_3"></a>

### 17.2.3 Scaling Speed

**Definition.** Scaling speed is the time from a rise in load to new capacity serving traffic.

**Purpose.** It sets how much headroom is needed while scaling catches up.

**What it includes.** Metric collection intervals. Decision delays. Node creation time. Image pull time. Application start and warm-up. Health check delays.

**Why it is needed.** Scaling from a decision to serving traffic often takes five to ten minutes when nodes are added. A spike that arrives in seconds needs capacity already running.

<a id="sec_17_2_4"></a>

### 17.2.4 Scheduled and Predictive Scaling

**Definition.** Scheduled and predictive scaling add capacity before expected load, based on calendars or forecasts.

**Purpose.** It meets known peaks without waiting for reactive scaling.

**What it includes.** Schedules for daily patterns. Event plans for sales and promotions. Forecast-based scaling where available. Raised minimums during peak periods.

**Why it is needed.** Promotions, campaigns and seasonal peaks are known in advance. Scaling for them in advance avoids the minutes of overload that reactive scaling allows.

<a id="sec_17_2_5"></a>

### 17.2.5 Limits on Scaling

**Definition.** Limits on scaling are the constraints that stop autoscaling from adding capacity.

**Purpose.** They prevent surprises when scaling is needed most.

**What it includes.** Service quotas per region. Provider capacity for specific instance types. Address space in subnets (<a href="ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">Chapter 10</a>). Database connection limits. Licence limits. Maximums set in the autoscaler.

**Why it is needed.** Autoscaling is only as good as the limits behind it. The retailer’s search reindex hit an instance quota in December (<a href="ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a>).

<a id="tbl-17-1"></a>



Table 17.1: Market examples of scaling and load testing tools (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Kubernetes scaling | <span data-product="kubernetes-cluster-autoscaler">Cluster Autoscaler</span>, <span data-product="karpenter">Karpenter</span>, <span data-product="keda">KEDA</span> | Signals supported, node selection and speed differ |
| Load testing | <span data-product="apache-jmeter">Apache JMeter</span>, <span data-product="grafana-k6">Grafana k6</span>, <span data-product="locust">Locust</span> | Scripting language, protocols and distributed test support differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The order platform scaled pods on requests per second and workers on queue depth. Node autoscaling added capacity in about seven minutes from the decision.

> [!WARNING]
>
> ### Common Pitfall
>
> CPU for a waiting service. A checkout service scales on CPU, but it spends most of its time waiting on the database. Response times double while CPU stays at 30 %, and no scaling happens. Scale on requests or latency.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a web service scales during a promotion.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Scale in advance, autoscale above the raised minimum | Known promotions | Ready at the start; cost of early capacity |
> | Autoscale on requests with high headroom | Unpredictable spikes | Responsive; minutes of strain |
> | Fixed capacity at expected peak | Short, very large events | Predictable; idle capacity |

<a id="sec-network-latency-throughput"></a>

## 17.3 Network Latency and Throughput

Networks have limits that appear only under load. This section describes the ones that most often affect solutions. <a href="#fig-17-3">Figure 17.3</a> shows the network limits that appear under load.



<a id="fig-17-3"></a>

![Network limits that appear under load](../../assets/diagrams/rendered/ch17-netlimits.png)

*Figure 17.3: Network limits that appear under load*



<a id="sec_17_3_1"></a>

### 17.3.1 Latency Components

**Definition.** Latency components are the parts of a request’s time spent in the network: resolution, connection, encryption, transit and queuing.

**Purpose.** They show where network time goes.

**What it includes.** DNS resolution. TCP and TLS handshakes. Round trips within zones, across zones and across regions. Queuing in busy components. Time in proxies and gateways.

**Why it is needed.** Connection set-up can cost more than the request itself. Reusing connections removes most of it.

<a id="sec_17_3_2"></a>

### 17.3.2 Throughput Limits

**Definition.** Throughput limits are the maximum data rates of instances, links and services.

**Purpose.** They cap how much data a solution can move.

**What it includes.** Bandwidth per instance type. Limits on links and interconnects (<a href="ch11-connectivity-patterns.md#sec-connectivity-patterns">Chapter 11</a>). Storage throughput per volume. Limits on gateways and firewalls. Burst allowances that run out.

**Why it is needed.** An instance with a burst allowance performs well in tests and slows down after hours of sustained load. Know which limits are bursts.

<a id="sec_17_3_3"></a>

### 17.3.3 Connection and Port Limits

**Definition.** Connection and port limits are the caps on simultaneous connections and source ports in balancers, databases and address translation.

**Purpose.** They are common, invisible causes of failure under load.

**What it includes.** Database connection limits. Connections per balancer target. Source ports available per address on NAT gateways. Connection tracking tables on firewalls and nodes. Idle timeouts.

**Why it is needed.** Address translation gives each public address a limited number of source ports per destination. Thousands of short connections to one provider can exhaust them, and calls fail silently.

<a id="sec_17_3_4"></a>

### 17.3.4 Connection Reuse

**Definition.** Connection reuse keeps connections open for many requests rather than opening one per request.

**Purpose.** It reduces latency and the use of connections and ports.

**What it includes.** Connection pools in applications. Keep-alive settings aligned across layers. Database proxies that share connections. HTTP/2 multiplexing. Idle timeouts longer in clients than in balancers, to avoid resets.

**Why it is needed.** A new connection per provider call uses far more ports and handshakes than a pool of open connections.

<a id="sec_17_3_5"></a>

### 17.3.5 Measuring the Network

**Definition.** Measuring the network collects metrics on latency, throughput, errors and limits at each network component.

**Purpose.** It shows network problems before users report them.

**What it includes.** Balancer metrics: connections, errors, latency. NAT metrics: ports in use, dropped connections. Flow logs (<a href="ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a>). Link utilization. Synthetic tests across paths. The *Infrastructure Engineering Handbook* covers network monitoring in depth.

**Why it is needed.** Network limits are reached quietly. Metrics on ports, connections and drops are the only warning.

**Example.** The order platform’s database proxies kept a pool of connections, which kept the managed database under its connection limit at peak.

> [!WARNING]
>
> ### Common Pitfall
>
> The port exhaustion. A service calls a provider through one NAT address, opening a new connection per call. At peak, source ports run out and 2 % of calls fail with timeouts that look like provider errors. Pool connections and watch port metrics.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a solution’s high-volume calls to an external provider leave the network.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pooled connections through NAT with enough addresses | Most cases | Simple; port metrics to watch |
> | Private connectivity to the provider | Provider offers it, volumes high | No NAT limits; provider-specific |
> | Direct public addresses per instance | Rare cases | No translation; larger attack surface |

*Developed as a case:* [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html).

<a id="sec-what-to-measure"></a>

## 17.4 What to Measure in Infrastructure

Infrastructure produces many signals. This section describes which ones matter for solution design. <a href="#fig-17-4">Figure 17.4</a> measures users’ experience first, then saturation and errors per layer.



<a id="fig-17-4"></a>

![What to measure: users’ experience first, then saturation and errors per layer](../../assets/diagrams/rendered/ch17-measure.png)

*Figure 17.4: What to measure: users’ experience first, then saturation and errors per layer*



<a id="sec_17_4_1"></a>

### 17.4.1 Signals from the User’s View

**Definition.** Signals from the user’s view measure what users experience: availability, latency and errors of their requests.

**Purpose.** They show whether the solution meets its targets.

**What it includes.** Request success rates per function. Latency percentiles, such as the 95th and 99th. Synthetic checks from outside. Real user measurements by country and device. Targets from the quality attributes (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>).

**Why it is needed.** Infrastructure can look healthy while users suffer. User-view signals come first; infrastructure signals explain them.

<a id="sec_17_4_2"></a>

### 17.4.2 Service Signals

**Definition.** Service signals measure each service’s requests, errors and duration.

**Purpose.** They locate problems in the call chain.

**What it includes.** Request rate, error rate and duration per service and route. Measurements at gateways and in the mesh (Chapters <a href="ch12-load-balancing.md#sec-traffic-management">12</a> and <a href="ch14-service-to-service-networking.md#sec-service-networking">14</a>). Dashboards per service. Alerts on targets, not on every change.

**Why it is needed.** Request, error and duration signals for every service give a consistent first view of where a problem is.

<a id="sec_17_4_3"></a>

### 17.4.3 Resource Signals

**Definition.** Resource signals measure the utilization, saturation and errors of infrastructure resources.

**Purpose.** They show which resource is the bottleneck.

**What it includes.** CPU, memory, disk and network utilization. Saturation: queues, waits, throttling. Errors: drops, retries, failures. The method of checking each resource for utilization, saturation and errors is described by <span data-source="gregg-use-method">Brendan Gregg</span>.

**Why it is needed.** Utilization alone hides problems. A disk at 60 % utilization with long queues is saturated.

<a id="sec_17_4_4"></a>

### 17.4.4 Limits and Quotas

**Definition.** Limits and quotas monitoring tracks how close each component is to its configured or provider limits.

**Purpose.** It warns before limits stop the solution.

**What it includes.** Quota use per service and region. Connection and port use. Address use in subnets. Storage and throughput limits. Alerts at thresholds, such as 70 % and 85 %.

**Why it is needed.** Limits fail suddenly. Monitoring them is the only way to act before they are reached.

<a id="sec_17_4_5"></a>

### 17.4.5 Telemetry for Capacity Planning

**Definition.** Telemetry for capacity planning keeps the history needed to forecast and size.

**Purpose.** It turns last year’s peak into this year’s plan.

**What it includes.** Long retention of key aggregates. Peak-hour data by component. Business volumes alongside technical load. Comparisons year over year.

**Why it is needed.** Detailed telemetry is kept for weeks; aggregates for capacity should be kept for years.

**Example.** The order platform’s dashboards started with checkout success and latency by country, then gateway, service and resource signals. Quotas, connections and NAT ports had alerts at 70 % and 85 %.

> [!WARNING]
>
> ### Common Pitfall
>
> Dashboards full of green. Every infrastructure dashboard is green while customers in one country cannot check out. No signal measures checkout from that country. Measure from the user’s view first.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide what alerts wake an on-call engineer.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Breaches of user-facing targets and imminent limits | Most solutions | Few, meaningful pages; target definitions needed |
> | Every resource threshold | Early stages | Nothing missed; alert fatigue |
> | Only outages reported by users | Low tiers | No noise; late detection |

*Developed as a case:* [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html).

<a id="sec-where-telemetry-goes"></a>

## 17.5 Where Telemetry Goes

Telemetry must be collected, processed, stored and paid for. This section describes the pipeline that carries it. <a href="#fig-17-5">Figure 17.5</a> shows telemetry collected once, processed and routed to stores by purpose.



<a id="fig-17-5"></a>

![Telemetry pipeline: collect once, process, route to stores by purpose](../../assets/diagrams/rendered/ch17-pipeline.png)

*Figure 17.5: Telemetry pipeline: collect once, process, route to stores by purpose*



<a id="sec_17_5_1"></a>

### 17.5.1 Telemetry Pipelines

**Definition.** A <span data-term="telemetry-pipeline">telemetry pipeline</span> collects metrics, logs and traces from sources, processes them and sends them to stores.

**Purpose.** It gives one controlled path for all telemetry.

**What it includes.** Collectors on nodes and in clusters. Standards for instrumentation, such as the <span data-source="opentelemetry-specification">OpenTelemetry</span> specification. Processing: filtering, sampling, enrichment, redaction. Routing to stores by type and purpose. Buffering during store outages.

**Why it is needed.** Without a pipeline, each team sends telemetry its own way to its own tool. A pipeline makes telemetry consistent and its cost controllable.

<a id="sec_17_5_2"></a>

### 17.5.2 Stores and Retention

**Definition.** Stores and retention describe where each type of telemetry is kept and for how long.

**Purpose.** They balance usefulness against cost.

**What it includes.** Metrics stores with long retention of aggregates. Log stores with short retention for detail and longer for audit logs. Trace stores with sampling. Archives in object storage. Retention set per data type and purpose.

**Why it is needed.** Keeping every log for a year is expensive and rarely useful. Retention per purpose keeps what is needed for as long as it is needed.

<a id="sec_17_5_3"></a>

### 17.5.3 Sampling and Volume Control

**Definition.** Sampling and volume control reduce telemetry volume while keeping its value.

**Purpose.** They keep telemetry costs proportional to the solution.

**What it includes.** Trace sampling: head-based or tail-based to keep errors and slow requests. Log levels and filtering. Metric cardinality limits. Budgets per team. Reports on volume by source.

**Why it is needed.** Telemetry volume grows with every new label and log line. Without controls, observability can cost more than the infrastructure it watches.

<a id="sec_17_5_4"></a>

### 17.5.4 Telemetry Across Regions and Accounts

**Definition.** Telemetry across regions and accounts is the design of where telemetry from many places is collected and viewed.

**Purpose.** It gives one view of a solution spread over regions and accounts.

**What it includes.** Collection per region with central views. Data residency for logs with personal data. Cross-account access for operations teams. Telemetry available during regional failures.

**Why it is needed.** An observability platform in one region goes dark with that region. During a regional failover, operators need telemetry most.

<a id="sec_17_5_5"></a>

### 17.5.5 Telemetry and Security

**Definition.** Telemetry and security cover the protection of telemetry and its use by security teams.

**Purpose.** Telemetry contains sensitive data and is evidence in incidents.

**What it includes.** Redaction of personal data and secrets. Access controls per data type. Integrity of audit logs. Forwarding to security monitoring. The *Detection and Incident Response Handbook*, [Chapter 5](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture) (Security Telemetry Architecture), describes security telemetry.

**Why it is needed.** Logs often contain tokens, addresses and customer data. Redaction at the pipeline protects every store downstream.

<a id="tbl-17-2"></a>



Table 17.2: Market examples of telemetry collection and observability platforms (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Telemetry collection | <span data-product="opentelemetry-collector">OpenTelemetry Collector</span>, <span data-product="prometheus">Prometheus</span> | Signals supported, processing features and scale differ |
| Observability platforms | <span data-product="amazon-cloudwatch">Amazon CloudWatch</span>, <span data-product="azure-monitor">Azure Monitor</span>, <span data-product="datadog">Datadog</span>, <span data-product="dynatrace">Dynatrace</span>, <span data-product="google-cloud-observability">Google Cloud Observability</span>, <span data-product="grafana-cloud">Grafana Cloud</span> | Pricing model, analysis features and multi-cloud support differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer’s platform team ran a collector standard on every cluster from year 2. Telemetry was stored in both EU regions, with checkout traces sampled at 10 % and all errors kept.

> [!WARNING]
>
> ### Common Pitfall
>
> Observability in the failed region. A team’s dashboards and alerts run in the primary region only. During a regional outage, operators have no view of the recovery region. Keep telemetry available in both.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where a multi-region solution’s telemetry is stored.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In each region, with central views | Tier 1 solutions | Available during failures; more setup |
> | In one region | Lower tiers | Simple; blind during that region’s failure |
> | In an external platform | Enterprise standard platform | Independent of regions; data residency and cost |

<a id="sec-peak-week-capacity"></a>

## 17.6 Worked Example — Peak Week Capacity for the Web Shop

**Context and constraints.** In year 3 the retailer planned the peak week around Black Friday. The year 2 December had exposed a database query regression (<a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>). Marketing expected 10 % more orders than the year before. Checkout had to stay below 800 ms at the 95th percentile.

**Approach.** The architect built the load model from year 2 telemetry and the marketing plan.

<a id="tbl-17-3"></a>



Table 17.3: The retailer’s Black Friday load plan

| Item | Plan |
|:---|:---|
| Peak orders | About 210,000 on Black Friday; peak hour about 12 times the yearly average hour, three times a normal December peak hour |
| Checkout services | Scaled in advance to plan plus 50 % headroom, six hours before the start |
| Database | Larger instance for the month; read replica for catalogue reads |
| Search and quotas | Quotas raised six weeks before (<a href="ch03-cloud-service-models-and-building-blocks.md#sec-cloud-service-models">Chapter 3</a>) |
| Load test | Peak plus headroom, one zone removed; payment provider stubbed |
| Alerts | Quotas, connections and NAT ports at 70 % and 85 % |



**Decisions.** The load test passed at 1.5 times the planned peak. Capacity went up the evening before. <a href="#fig-17-6">Figure 17.6</a> shows the peak week capacity and the egress limit the load test missed.



<a id="fig-17-6"></a>

![Peak week capacity. Dashed arrows: the egress limit missed by the load test and its fix](../../assets/diagrams/rendered/ch17-peak.png)

*Figure 17.6: Peak week capacity. Dashed arrows: the egress limit missed by the load test and its fix*



**Failure scenario.** At 09:40 on Black Friday, the NAT port alert fired at 85 %, and payment calls began timing out. About 2 % of payment attempts failed for 25 minutes. The payment adapter opened a new connection for each call, and the load test had stubbed the provider, so egress was never tested.

**Outcome.** Operators added two NAT addresses per zone, and errors stopped. The payment adapter gained a connection pool the following week. Checkout stayed at 620 ms at the 95th percentile on Black Friday. The next day, a regional outage moved checkout to the second region (<a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>). Later load tests used the provider’s test environment, so egress was part of every test.

> [!NOTE]
>
> ### Review Checklist — Performance, Capacity and Observability
>
> - □ Capacity comes from a load model of the peak, built from business volumes and telemetry.
> - □ Headroom covers the loss of a zone, forecast error and spikes.
> - □ Known peaks are met by scaling in advance; autoscaling covers the rest.
> - □ Scaling signals match what limits each service.
> - □ Quotas, connections, ports and addresses are monitored with alerts before limits.
> - □ Load tests include external paths and egress, not only the solution’s own services.
> - □ Monitoring starts from the user’s view and explains it with service and resource signals.
> - □ Telemetry flows through one pipeline, with retention, sampling and availability in every region.

*Developed as a case:* [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html).

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- Plan capacity from a load model of the peak, with headroom for failure and error.
- Autoscaling handles variation; known peaks need capacity in place before they start.
- Connection, port and address limits are part of capacity, and they fail silently.
- Measure from the user’s view first; use resource saturation and errors to explain it.
- One telemetry pipeline keeps signals consistent, costs controlled and data available during failures.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  What is the ratio between your peak hour and your average, and is your capacity plan based on it?
2.  How long does your autoscaling take from a rise in load to serving traffic?
3.  Which network limits in your solutions are monitored?
4.  Do your load tests include external providers and egress?
5.  Where would your telemetry be during a failure of your primary region?

<a id="sec_17_8"></a>

## 17.8 Further Reading

- *Solutions Architecture Handbook*, [Chapter 14](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch14-observability-reliability-and-sre.md#sec_ch_14) (Observability, Reliability and SRE): observability and reliability in solution designs.
- *Software Architecture Handbook*, [Chapter 19](https://github.com/cesarcastrocuba/handbook-software-architecture/blob/read/manuscript/chapters/ch19-performance-concurrency.md#sec-performance-concurrency) (Performance and Concurrency by Design): performance inside the code.
- *Detection and Incident Response Handbook*, [Chapter 5](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture) (Security Telemetry Architecture): security telemetry.
- <span data-source="opentelemetry-specification">OpenTelemetry</span> specification: instrumentation and collection standards.

---

← [16. Disaster Recovery and Multi-Region Architecture](ch16-disaster-recovery-and-multi-region.md) · [Contents](../../README.md) · [18. Cost-Aware Infrastructure Design](ch18-cost-aware-infrastructure.md) →
