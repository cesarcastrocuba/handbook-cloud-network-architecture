← [12. Load Balancing and Traffic Management](ch12-load-balancing.md) · [Contents](../../README.md) · [14. Service-to-Service Networking](ch14-service-to-service-networking.md) →

<a id="sec-edge-delivery"></a>

# 13. DNS, CDN and Edge Delivery

Users meet a solution first at its edge: the name they resolve, the cache that answers them and the protection that filters their traffic. These services sit far from the solution’s own infrastructure, often with another provider, and yet they decide much of its speed and availability. This chapter describes DNS architecture for solutions and anycast delivery. It covers content delivery networks, web application firewalls and DDoS protection at the edge, and compute that runs at the edge. It closes with serving the retailer’s product images to nine countries.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution serves users in several countries and pages are slow far from the region.
> - A promotion floods the origin with requests that a cache should have answered.
> - Internal names resolve differently in the cloud, in colocation and in stores.
> - The web shop faces bots, credential stuffing or a volumetric attack.
> - Teams want to run logic close to users and do not know what belongs there.

> [!TIP]
>
> ### Key Takeaway
>
> DNS, CDN and edge protection are part of the solution’s architecture, not an afterthought for the network team. Names resolve correctly from every place that uses them. Caches are designed with explicit keys and lifetimes so that most requests never reach the origin. The edge filters attacks before they reach the region, and the origin accepts traffic only from the edge.

<a id="sec-dns-architecture"></a>

## 13.1 DNS Architecture for Solutions

DNS turns names into addresses for users, applications and services. This section describes how solutions design and depend on it. <a href="#fig-13-1">Figure 13.1</a> separates public zones for customers from private zones and resolvers.



<a id="fig-13-1"></a>

![DNS for a solution: public zones for customers, private zones and resolvers for internal names](../../assets/diagrams/rendered/ch13-dns.png)

*Figure 13.1: DNS for a solution: public zones for customers, private zones and resolvers for internal names*



<a id="sec_13_1_1"></a>

### 13.1.1 Public DNS for Solutions

**Definition.** Public DNS for solutions is the set of zones and records that let customers and partners find a solution’s internet-facing services.

**Purpose.** It is the first step of every customer request.

**What it includes.** Zones for the enterprise’s domains, hosted on resilient DNS services. Records for web, API and mail entry points. Health-checked or steered records (<a href="ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>). DNSSEC signing where the enterprise has decided to use it. Change control for records.

**Why it is needed.** If public DNS fails, the solution is unreachable even when every server is healthy. DNS hosting needs the same availability as the solution, or higher.

<a id="sec_13_1_2"></a>

### 13.1.2 Private DNS and Resolvers

**Definition.** <span data-term="private-dns">Private DNS</span> is the set of zones and resolvers that serve internal names to workloads, sites and administrators.

**Purpose.** It lets internal services and private endpoints be found without exposing names on the internet.

**What it includes.** Private zones for internal domains and for managed services reached by private endpoints (<a href="ch11-connectivity-patterns.md#sec-connectivity-patterns">Chapter 11</a>). Central resolvers in the hubs. Forwarding rules between cloud, colocation and sites. Zones linked to each network that needs them.

**Why it is needed.** Private DNS is one of the most fragile shared services. A missing link or forwarding rule breaks one region or one site while everything else works.

<a id="sec_13_1_3"></a>

### 13.1.3 Split-Horizon Names

**Definition.** Split-horizon names are names that resolve to different addresses depending on where the query comes from.

**Purpose.** They let the same name reach a private address inside and a public address outside.

**What it includes.** A public zone and a private zone with the same name. Records that differ by audience. Rules for which networks see which zone. Documentation of every split name.

**Why it is needed.** Split horizon is useful for private endpoints and internal access. It confuses troubleshooting when nobody knows which answer a client gets. Keep the list of split names short and documented.

<a id="sec_13_1_4"></a>

### 13.1.4 DNS as a Dependency

**Definition.** DNS as a dependency is the recognition that almost every component in a solution needs DNS to work.

**Purpose.** It places DNS among the tier 0 services in resilience design.

**What it includes.** Resolvers in every zone and region. Caching on clients and nodes. Records with time-to-live values chosen for change and failure. Monitoring of resolution from workloads, sites and outside. DNS in every failover drill.

**Why it is needed.** The retailer classed DNS as tier 0 with identity, transit and keys. The *Enterprise Cloud Strategy Handbook*, <a href="ch19-identity-access-and-security.md#sec-security-by-design">Chapter 19</a> (Infrastructure Resilience Strategy), sets these tiers. A solution’s design shows which names it depends on.

<a id="sec_13_1_5"></a>

### 13.1.5 Names for Services and Environments

**Definition.** Names for services and environments are the conventions that make names predictable across solutions.

**Purpose.** They make names readable, automatable and safe to change.

**What it includes.** A domain per purpose: public, internal, private endpoints. Subdomains per environment and region. Names for services, not for servers. Records created by the deployment pipeline, not by hand.

**Why it is needed.** Names that include server names or addresses break when infrastructure changes. Names for services survive moves between regions and providers.

**Example.** The retailer’s order platform used a public zone with steered records for the web shop and APIs. Its internal services used a private zone per environment, created by the deployment pipeline.

> [!WARNING]
>
> ### Common Pitfall
>
> The resolver in one place. Stores and colocation forward internal queries to resolvers in one cloud region. A regional outage stops name resolution for store systems that are themselves healthy. Place resolvers and forwarding paths in more than one region.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where internal name resolution for a hybrid estate is anchored.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central resolvers in each cloud hub with forwarding to colocation | Most of the estate is in the cloud | Simple rules; hubs become tier 0 |
> | Resolvers in colocation, forwarding to the cloud | Most systems remain on premises | Familiar; cloud depends on colocation |
> | Both, with conditional forwarding per zone | Mixed estates | Resilient; more rules to maintain |

<a id="sec-anycast-global-delivery"></a>

## 13.2 Anycast and Global Delivery

Global services reach users from many locations at once. This section describes anycast and how it shapes delivery. <a href="#fig-13-2">Figure 13.2</a> shows one address announced from many locations, each user reaching the nearest.



<a id="fig-13-2"></a>

![Anycast: one address announced from many locations, each user routed to the nearest healthy one](../../assets/diagrams/rendered/ch13-anycast.png)

*Figure 13.2: Anycast: one address announced from many locations, each user routed to the nearest healthy one*



<a id="sec_13_2_1"></a>

### 13.2.1 Anycast

**Definition.** <span data-term="anycast">Anycast</span> is a routing method in which the same address is announced from many locations, so that each user reaches the nearest one.

**Purpose.** It brings services close to users and absorbs failures and attacks across many locations.

**What it includes.** One address announced by BGP from many points of presence. Routing that sends users to the nearest location by network distance. Withdrawal of announcements from failed locations. Used by DNS services, CDNs and global balancers. Operating practice is described in <span data-source="rfc-4786">RFC 4786</span>.

**Why it is needed.** Anycast lets a provider spread load and attacks over hundreds of locations. Solutions use it through managed services rather than running it themselves.

<a id="sec_13_2_2"></a>

### 13.2.2 Points of Presence

**Definition.** Points of presence are the locations where a global provider terminates user connections.

**Purpose.** They set how close the edge is to the solution’s users.

**What it includes.** Locations per country and region. Capacity per location. Peering with local internet providers. Features available in each location. Regulatory constraints in some countries.

**Why it is needed.** A provider with no presence in a country serves its users from a neighbour. For most retail sites this adds tens of milliseconds; for some regions it adds more.

<a id="sec_13_2_3"></a>

### 13.2.3 Edge to Origin Paths

**Definition.** Edge to origin paths are the network routes between the edge locations and the solution’s origin in its region.

**Purpose.** They carry every request that the edge cannot answer.

**What it includes.** Provider backbones from edge to region. Persistent connections from edge to origin. Shielding layers that reduce origin requests. Private connectivity from edge to origin where offered.

**Why it is needed.** The edge hides internet distance for cached content. Uncached requests still travel to the origin, so the origin path matters for checkout and account pages.

<a id="sec_13_2_4"></a>

### 13.2.4 Latency Budgets at the Edge

**Definition.** Latency budgets at the edge set how much of a page’s time can be spent before requests reach the solution.

**Purpose.** They connect edge design to the solution’s quality targets (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>).

**What it includes.** DNS resolution time. Connection and TLS time to the edge. Cache response time. Origin round trip for uncached content. Measurement from real users by country.

**Why it is needed.** A page budget of two seconds leaves little room if DNS and TLS take half a second. Measure from users’ networks, not from the cloud.

<a id="sec_13_2_5"></a>

### 13.2.5 Delivery Across Countries

**Definition.** Delivery across countries is the design of names, caches and content for users in several countries and languages.

**Purpose.** It gives each country fast, correct content.

**What it includes.** Country paths or domains. Content variants by language and currency. Cache keys that include country where content differs. Legal requirements on data and content per country. Measurement per country.

**Why it is needed.** A cache that ignores country can serve one country’s prices to another. A cache that varies on too much has few hits. The cache key is a design decision.

**Example.** The retailer’s web shop served nine countries from one domain with country paths. The edge provider had locations in all nine countries.

> [!WARNING]
>
> ### Common Pitfall
>
> The cache that served the wrong country. A page with prices is cached without the country in its key. Shoppers in one country see another country’s prices for 20 minutes. Put every input that changes content into the cache key.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a multi-country web shop is addressed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One domain with country paths | Shared brand and platform | Simple certificates and caching; country in every key |
> | Country domains | Strong local brands or legal needs | Local presence; more certificates and zones |
> | Subdomains per country | Middle ground | Separation per country; more DNS records |

<a id="sec-content-delivery-networks"></a>

## 13.3 Content Delivery Networks

Content delivery networks cache and serve content from the edge. This section describes how solutions use them. <a href="#fig-13-3">Figure 13.3</a> follows a request through the edge cache and shield cache to the origin.



<a id="fig-13-3"></a>

![CDN request path: edge cache, shield cache, then origin](../../assets/diagrams/rendered/ch13-cdn.png)

*Figure 13.3: CDN request path: edge cache, shield cache, then origin*



<a id="sec_13_3_1"></a>

### 13.3.1 Content Delivery Networks

**Definition.** A <span data-term="content-delivery-network">content delivery network</span> is a distributed set of edge caches that serve content to users from locations close to them.

**Purpose.** It reduces latency for users and load on the origin.

**What it includes.** Edge caches in many locations. Rules for what to cache and for how long. Cache keys built from the request. Purge and invalidation. TLS at the edge. Logs and metrics on hits and misses. HTTP caching semantics follow <span data-source="rfc-9111">RFC 9111</span>.

**Why it is needed.** A good CDN design answers most requests at the edge. The origin then sizes for misses and dynamic pages, not for all traffic.

<a id="sec_13_3_2"></a>

### 13.3.2 Cache Keys and Lifetimes

**Definition.** Cache keys and lifetimes define which requests share a cached response and how long it remains valid.

**Purpose.** They set the hit ratio and the freshness of content.

**What it includes.** Keys from host, path and selected query parameters and headers. Removal of parameters that do not change content, such as tracking tags. Lifetimes per content type. Versioned file names for assets so that lifetimes can be long. Stale content served while revalidating.

**Why it is needed.** Most poor hit ratios come from keys that include too much. A tracking parameter in the key makes every link a new object.

<a id="sec_13_3_3"></a>

### 13.3.3 Static and Dynamic Content

**Definition.** Static and dynamic content describes whether a response is the same for many users or built for each request.

**Purpose.** It sets what can be cached and what must reach the origin.

**What it includes.** Static assets: images, scripts, styles, fonts. Semi-static pages: catalogue pages cached for minutes. Dynamic pages: carts, checkout, accounts. Fragments cached separately from personal parts. Rules that never cache personal data.

**Why it is needed.** Catalogue pages change rarely and are read often. Caching them for even a minute removes most of their load from the origin.

<a id="sec_13_3_4"></a>

### 13.3.4 Origins and Shielding

**Definition.** Origins and shielding describe where content comes from and how a central cache layer protects the origin.

**Purpose.** They keep the origin from receiving one miss per edge location.

**What it includes.** Object storage origins for images and assets. Service origins for pages and APIs. A shield cache in one location near the origin. Origin access limited to the CDN. Failover between origins.

**Why it is needed.** Without shielding, a purge triggers one request from every edge location. With it, the origin receives one.

<a id="sec_13_3_5"></a>

### 13.3.5 Invalidation and Releases

**Definition.** Invalidation and releases describe how cached content is updated when it changes.

**Purpose.** They keep content fresh without losing the cache.

**What it includes.** Versioned names for assets, which need no purge. Purges by tag or path for pages. Release steps that warm caches. Limits on purge rates. Monitoring of hit ratio after releases.

**Why it is needed.** A full purge before a peak sends all traffic to the origin at once. Purge narrowly and avoid purges just before peaks.

**Example.** The retailer’s product images were served from object storage in the primary region through the CDN with a shield cache. Catalogue pages were cached for five minutes per country.

> [!WARNING]
>
> ### Common Pitfall
>
> The purge before the sale. A team purges the whole CDN an hour before Black Friday to publish new banners. The origin receives full traffic and slows down at the start of the sale. Use versioned names and narrow purges.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how long catalogue pages are cached at the edge.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Minutes, with purge on price changes | Prices and stock change often | Fresh and fast; purge integration |
> | Seconds, with stale-while-revalidate | Very volatile pages | Fresh; more origin load |
> | Not cached | Pages personalised per user | Simplest correctness; origin carries all load |

<a id="sec-waf-and-ddos"></a>

## 13.4 WAF and DDoS Protection at the Edge

Internet-facing solutions are attacked continuously. This section describes the protection placed at the edge. <a href="#fig-13-4">Figure 13.4</a> stacks the edge protections in front of an origin locked to the edge.



<a id="fig-13-4"></a>

![Edge protection layers: DDoS absorption, web firewall rules, bot controls, origin locked to the edge](../../assets/diagrams/rendered/ch13-protect.png)

*Figure 13.4: Edge protection layers: DDoS absorption, web firewall rules, bot controls, origin locked to the edge*



<a id="sec_13_4_1"></a>

### 13.4.1 Web Application Firewalls

**Definition.** A <span data-term="web-application-firewall">web application firewall</span> inspects HTTP requests and blocks those that match attack patterns or violate rules.

**Purpose.** It protects applications from common web attacks before they reach the code.

**What it includes.** Managed rule sets for common attacks, such as injection and cross-site scripting. Custom rules for the solution. Modes for detection and blocking. Exclusions for known false positives. Logs for security monitoring. Placement at the edge or at the regional balancer.

**Why it is needed.** A web firewall does not fix vulnerable code, but it blocks a large share of automated attacks. It also buys time when a new vulnerability is announced.

<a id="sec_13_4_2"></a>

### 13.4.2 DDoS Protection

**Definition.** DDoS protection absorbs and filters traffic floods that aim to exhaust a solution’s network or capacity.

**Purpose.** It keeps the solution reachable during attacks.

**What it includes.** Network-level protection included with the provider or the edge service. Advanced protection with response teams and cost protection. Absorption across many locations by anycast. Application-level protection with rate limits and challenges. Plans for who acts during an attack.

**Why it is needed.** Volumetric attacks exceed any single region’s capacity. Absorbing them at the edge across many locations is the only practical defence.

<a id="sec_13_4_3"></a>

### 13.4.3 Locking the Origin to the Edge

**Definition.** Locking the origin to the edge means the origin accepts traffic only from the edge service.

**Purpose.** It stops attackers from bypassing edge protection by going straight to the origin.

**What it includes.** Origin addresses not published. Network rules that allow only the edge provider’s ranges. Secret headers or mutual TLS between edge and origin. Private connectivity from edge to origin where offered. Tests that direct access fails.

**Why it is needed.** Edge protection is useless if the origin is open. Attackers look for origin addresses in old DNS records and certificates.

<a id="sec_13_4_4"></a>

### 13.4.4 Bot Management

**Definition.** Bot management identifies and handles automated traffic, allowing good bots and blocking or challenging bad ones.

**Purpose.** It protects capacity, accounts and stock from scripts.

**What it includes.** Signatures and behaviour analysis. Challenges for suspicious clients. Allow lists for search engines, partners and monitoring. Limits on login, account creation and checkout. Reports on bot share by path.

**Why it is needed.** Bots buy limited stock, test stolen passwords and scrape prices. Rules tuned only for volume miss slow, careful bots.

<a id="sec_13_4_5"></a>

### 13.4.5 Edge Protection Operations

**Definition.** Edge protection operations are the tasks that keep edge rules effective: tuning, monitoring and response.

**Purpose.** They keep protection from blocking customers or drifting out of date.

**What it includes.** Rule changes in code with review. Detection mode before blocking for new rules. Alerts for blocked traffic spikes. Joint playbooks with the security operations team. Reviews after attacks. Controls are described in the *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture).

**Why it is needed.** A rule that blocks real customers costs revenue quietly. Monitor blocked requests by path and country, not only attacks stopped.

**Example.** The retailer’s web shop and APIs used the edge provider’s web firewall and DDoS protection. The origin balancers allowed only the edge provider’s address ranges and checked a secret header.

> [!WARNING]
>
> ### Common Pitfall
>
> The open origin. A web shop’s old DNS record still points to its origin balancer. Attackers find it and send their flood directly, bypassing the edge. Lock the origin to the edge and remove old records.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where the web application firewall runs.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At the edge provider | Internet-facing web and APIs | Blocks attacks far from the origin; edge rule language |
> | At the regional balancer | Regional or internal applications | Close to the application; attacks reach the region |
> | Both | High-risk services | Layered protection; two rule sets to tune |

<a id="sec-compute-at-the-edge"></a>

## 13.5 Compute at the Edge

Edge platforms can run code in their locations. This section describes what fits there. <a href="#fig-13-5">Figure 13.5</a> keeps light logic at the edge and state and business rules in the region.



<a id="fig-13-5"></a>

![Compute at the edge: light logic near users, state and business rules in the region](../../assets/diagrams/rendered/ch13-edgecode.png)

*Figure 13.5: Compute at the edge: light logic near users, state and business rules in the region*



<a id="sec_13_5_1"></a>

### 13.5.1 Edge Functions

**Definition.** Edge functions are small programs that run in a CDN’s locations on each request or response.

**Purpose.** They add logic close to users without a round trip to the region.

**What it includes.** Functions in lightweight isolates or WebAssembly runtimes. Triggers on requests and responses. Strict limits on time, memory and network calls. Small key-value stores at the edge. Deployment to all locations at once.

**Why it is needed.** Edge functions suit simple, fast logic. They do not suit work that needs the solution’s databases.

<a id="sec_13_5_2"></a>

### 13.5.2 What Belongs at the Edge

**Definition.** What belongs at the edge is the set of functions that gain from running near users and need little state.

**Purpose.** It keeps edge logic small and safe.

**What it includes.** Redirects and rewrites. Header changes and security headers. Country and language selection. Image resizing and format conversion. A/B test assignment. Simple authentication checks on tokens.

**Why it is needed.** Logic that needs prices, stock or customer data belongs in the region. Copying it to the edge creates a second system to keep correct.

<a id="sec_13_5_3"></a>

### 13.5.3 Image and Media Optimisation

**Definition.** Image and media optimisation adapts images to each device: size, format and quality.

**Purpose.** It reduces page weight and speeds up pages, especially on mobile networks.

**What it includes.** Resizing on request with results cached. Modern formats where browsers support them. Quality settings per image type. Limits on sizes that can be requested. Original images kept in storage.

**Why it is needed.** Images are often most of a page’s weight. Serving the right size and format is one of the largest performance gains available.

<a id="sec_13_5_4"></a>

### 13.5.4 Edge AI Inference

**Definition.** Edge AI inference runs small models in edge locations close to users.

**Purpose.** It reduces latency for simple AI tasks in the request path.

**What it includes.** Small models for classification, moderation or ranking. Runtimes offered by edge platforms. Limits on model size and time. Fallback to regional models. The store edge inference described in <a href="ch09-hybrid-and-edge-solutions.md#sec-hybrid-and-edge">Chapter 9</a> is a different case: models on the enterprise’s own devices.

**Why it is needed.** Most AI calls in enterprise solutions need larger models and enterprise data. Edge inference suits narrow tasks where milliseconds matter.

<a id="sec_13_5_5"></a>

### 13.5.5 Governing Edge Code

**Definition.** Governing edge code applies the same controls to edge functions as to other production code.

**Purpose.** It prevents edge logic from becoming an unreviewed second application.

**What it includes.** Code in repositories with review. Tests before deployment. Staged rollouts where the platform allows. Logs and metrics. An inventory of functions and owners.

**Why it is needed.** Edge functions deploy worldwide in seconds. A bug reaches every user at once, so staged rollout and fast rollback matter more than elsewhere.

<a id="tbl-13-1"></a>



Table 13.1: Market examples of CDN, DNS and edge services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| CDN and edge security | <span data-product="akamai-cdn">Akamai</span>, <span data-product="amazon-cloudfront">Amazon CloudFront</span>, <span data-product="azure-front-door">Azure Front Door</span>, <span data-product="google-cloud-cdn">Cloud CDN</span>, <span data-product="cloudflare-application-services">Cloudflare</span>, <span data-product="fastly">Fastly</span> | Locations, rule languages, bot management and bundled firewall and DDoS features differ |
| Managed DNS | <span data-product="amazon-route-53">Amazon Route 53</span>, <span data-product="azure-dns">Azure DNS</span>, <span data-product="google-cloud-dns">Cloud DNS</span> | Steering policies, private zones and resolver features differ |
| Edge compute | <span data-product="cloudflare-workers">Cloudflare Workers</span>, <span data-product="cloudfront-functions">CloudFront Functions</span>, <span data-product="fastly-compute">Fastly Compute</span> | Runtime, limits, state options and pricing differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer used edge functions for country selection, security headers and image resizing. Prices and stock stayed in the order platform.

> [!WARNING]
>
> ### Common Pitfall
>
> Business logic at the edge. A team implements promotion rules in an edge function to make pages faster. Prices at the edge drift from prices in checkout, and customers see one price and pay another. Keep business rules in one place.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide where image resizing happens.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At the edge, cached | Many sizes and devices | Fast, little storage; edge platform features |
> | At upload, fixed sizes in storage | Few sizes, simple pages | Predictable; storage and fixed sizes |
> | In a regional service | Special processing needs | Full control; latency and origin load |

<a id="sec-serving-product-images"></a>

## 13.6 Worked Example — Serving Product Images to Nine Countries

**Context and constraints.** In year 2 the web shop served nine countries. Product images were the largest part of page weight. The live image set was about 1.2 million files, around 9 TB, in object storage in the primary region. Pages had to load within the checkout and browsing budgets from every country (<a href="ch02-infrastructure-requirements.md#sec-infrastructure-requirements">Chapter 2</a>).

**Approach.** The architect designed image delivery through the CDN.

<a id="tbl-13-2"></a>



Table 13.2: The retailer’s image delivery design

| Concern | Design |
|:---|:---|
| Origin | Object storage in the primary region, replicated to the second region; access only from the CDN |
| Shielding | Shield cache near the primary region |
| Sizes and formats | Resized at the edge on request, cached; modern formats where supported |
| Cache key | Path, size and format only |
| Lifetime | One year, with versioned file names on change |
| Failover | CDN switches to the replica origin if the primary fails |



**Decisions.** Images used versioned names, so no purges were needed. The second region’s replica became a second origin. <a href="#fig-13-6">Figure 13.6</a> shows product image delivery and the cache key problem found at a promotion.



<a id="fig-13-6"></a>

![Product image delivery. Dashed arrows: the cache key problem found at a promotion and its fix](../../assets/diagrams/rendered/ch13-images.png)

*Figure 13.6: Product image delivery. Dashed arrows: the cache key problem found at a promotion and its fix*



**Failure scenario.** At the first spring promotion, origin requests rose sharply and image storage throttled. Marketing emails added tracking tags to image links, and the CDN rule included every query parameter in the cache key. Each email created new cache objects, and the hit ratio fell to 61 %.

**Outcome.** The cache key was limited to path, size and format, and other parameters were dropped. The hit ratio rose to 96 %, and origin requests fell by about 90 %. The cache key became a fitness function that warned when a rule added parameters (<a href="ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>).

> [!NOTE]
>
> ### Review Checklist — DNS, CDN and Edge Delivery
>
> - □ Public DNS is hosted on a resilient service and monitored from outside.
> - □ Private resolvers and forwarding exist in more than one region.
> - □ Every name a solution depends on is listed in its design.
> - □ Cache keys include only what changes content, and include everything that does.
> - □ Assets use versioned names; purges are narrow and avoided before peaks.
> - □ Web firewall and DDoS protection cover every internet-facing entry point.
> - □ Origins accept traffic only from the edge.
> - □ Edge functions hold no business rules and deploy through reviewed pipelines.

*Developed as a case:* [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html).

<a id="sec_13_7"></a>

## 13.7 Chapter Review

<a id="sec_13_7_1"></a>

### 13.7.1 Key Takeaways

- DNS is a tier 0 dependency: design public and private resolution for failure in every region.
- Anycast brings services close to users and spreads attacks across many locations.
- The CDN’s cache key and lifetimes decide the hit ratio and the origin’s size.
- Edge protection works only when the origin accepts traffic from the edge alone.
- Edge compute suits light, stateless logic; business rules stay in the region.

<a id="sec_13_7_2"></a>

### 13.7.2 Review Questions

1.  Which names does your most important solution depend on, and where are they resolved?
2.  What is your CDN hit ratio, and what is in your cache keys?
3.  Could an attacker reach your origin without passing through the edge?
4.  How are rules in your web firewall tested before they block traffic?
5.  What logic runs at your edge today, and who owns it?

<a id="sec_13_8"></a>

## 13.8 Further Reading

- *Security Architecture Handbook*, [Chapter 11](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch11-network-security-architecture.md#sec-network-security-architecture) (Network Security Architecture): edge protection, web firewalls and DDoS.
- *Solutions Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch12-infrastructure-and-cloud-architecture.md#sec_ch_12) (Infrastructure and Cloud Architecture): delivery in solution designs.
- <span data-source="rfc-9111">RFC 9111</span>: HTTP caching.
- <span data-source="rfc-4786">RFC 4786</span>: operation of anycast services.

---

← [12. Load Balancing and Traffic Management](ch12-load-balancing.md) · [Contents](../../README.md) · [14. Service-to-Service Networking](ch14-service-to-service-networking.md) →
