← [18. Cost-Aware Infrastructure Design](ch18-cost-aware-infrastructure.md) · [Contents](../../README.md) · [20. Migrating Workloads](ch20-migrating-workloads.md) →

<a id="sec-security-by-design"></a>

# 19. Identity, Access and Security by Design

Security in cloud solutions is decided largely by infrastructure design: who and what can act, which paths exist and which data is encrypted with which keys. Security architecture is the subject of its own books; this chapter covers what the solution and infrastructure architect must design in. It describes the identities of people and workloads, roles and least privilege in solutions and private by default. It covers encryption and keys in infrastructure, and the permissions of agents that touch cloud accounts. It closes with least privilege for the retailer’s platform agents.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A solution design reaches review with access described as “admins and the application”.
> - Workloads use long-lived keys stored in configuration files.
> - Services are reachable from the internet because that was the default.
> - Nobody can say which keys protect which data or who can use them.
> - An AI agent is about to receive permissions in a cloud account or cluster.

> [!TIP]
>
> ### Key Takeaway
>
> Every actor, person, workload or agent, has its own identity and only the permissions its tasks need, granted for the time it needs them. Services are private by default and exposed only through designed entry points. Data is encrypted with keys whose owners and users are known. Agents get narrower permissions than people, through designed actions, with approvals for changes that matter.

<a id="sec-identities"></a>

## 19.1 Identities of People and Workloads

Every action in a cloud account is taken by an identity. This section describes the kinds of identity a solution design must cover. <a href="#fig-19-1">Figure 19.1</a> shows people, workloads and agents, each from a trusted source.



<a id="fig-19-1"></a>

![Identities in a solution: people, workloads and agents, each from a trusted source](../../assets/diagrams/rendered/ch19-identities.png)

*Figure 19.1: Identities in a solution: people, workloads and agents, each from a trusted source*



<a id="sec_19_1_1"></a>

### 19.1.1 Human Identities

**Definition.** Human identities are the accounts that people use to access cloud consoles, clusters and tools.

**Purpose.** They tie every human action to a person.

**What it includes.** Federation from the enterprise directory. Strong authentication with phishing-resistant methods. No local users in cloud accounts. Groups per role and solution. Joiner, mover and leaver processes. The *Security Architecture Handbook*, [Chapter 6](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch06-identity-architecture.md#sec-identity-architecture) (Identity Architecture), describes the enterprise design.

**Why it is needed.** Local cloud users outlive the people who created them. Federation removes access when someone leaves the enterprise.

<a id="sec_19_1_2"></a>

### 19.1.2 Workload Identities

**Definition.** A <span data-term="workload-identity">workload identity</span> is an identity issued to a running service or job, used to access cloud services without stored secrets.

**Purpose.** It removes long-lived keys from applications.

**What it includes.** Identities bound to service accounts, functions or instances. Short-lived tokens issued by the platform. Federation between clusters and cloud identity services. Identities across providers through federation. One identity per service, not per team.

**Why it is needed.** Long-lived keys in configuration leak through repositories, logs and images. Workload identities issue tokens that expire in minutes to an hour.

<a id="sec_19_1_3"></a>

### 19.1.3 Agent Identities

**Definition.** Agent identities are identities issued to AI agents that act in systems, distinct from the people they work for and from ordinary services.

**Purpose.** They make agent actions traceable and separately controllable.

**What it includes.** One identity per agent and environment. A written mandate for each agent. Short-lived credentials. No membership in human groups. Logs that link actions to the agent and the request that triggered them.

**Why it is needed.** Agents running with a person’s credentials make every action look like the person’s. Separate identities let controls and audits treat agents as agents.

<a id="sec_19_1_4"></a>

### 19.1.4 Break-Glass Access

**Definition.** Break-glass access is the emergency path to administrative rights when normal access fails.

**Purpose.** It keeps recovery possible during identity outages and incidents.

**What it includes.** A small number of emergency accounts. Credentials held securely and split between people. Alerts on every use. Regular tests. Separate break-glass for the recovery vault (<a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>).

**Why it is needed.** An identity provider outage can lock everyone out of the cloud. Break-glass access is rarely used and must work when it is.

<a id="sec_19_1_5"></a>

### 19.1.5 Identity as a Recovery Dependency

**Definition.** Identity as a recovery dependency treats identity services as part of every solution’s recovery design.

**Purpose.** It prevents recoveries that fail because nobody can log in.

**What it includes.** Identity services in both regions. Workload identity issuers available in the recovery region. Recovery identity separate from production for rebuilds. Tests that include sign-in.

**Why it is needed.** Design review of the order platform found identity in only one region (Chapter 1). Identity is tier 0.

**Example.** The order platform’s services used workload identities for every cloud service from go-live. Engineers signed in through the enterprise directory; no local cloud users existed.

> [!WARNING]
>
> ### Common Pitfall
>
> The key in the image. A team bakes a cloud access key into a container image for convenience. The image is pushed to a public registry by mistake, and the key is used within hours. Use workload identities, not stored keys.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a cluster workload accesses a managed database.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Workload identity with database identity integration | Database supports it | No stored secrets; integration setup |
> | Secret from a secrets manager, rotated automatically | Database needs passwords | Managed secret; rotation to operate |
> | Password in configuration | Never for production | Simple; leaks and no rotation |

<a id="sec-least-privilege"></a>

## 19.2 Roles and Least Privilege in Solutions

Identities need permissions. This section describes how to grant only what is needed. <a href="#fig-19-2">Figure 19.2</a> shows roles per task, boundaries above them and elevation when needed.



<a id="fig-19-2"></a>

![Least privilege: roles per task, boundaries above, elevation when needed](../../assets/diagrams/rendered/ch19-roles.png)

*Figure 19.2: Least privilege: roles per task, boundaries above, elevation when needed*



<a id="sec_19_2_1"></a>

### 19.2.1 Least Privilege

**Definition.** <span data-term="least-privilege">Least privilege</span> means each identity has only the permissions needed for its tasks, for as long as it needs them.

**Purpose.** It limits the damage from mistakes and compromised identities.

**What it includes.** Roles per task rather than per person. Permissions scoped to resources and actions. Time-limited elevation for rare tasks. Regular reviews that remove unused permissions. Tools that compare granted and used permissions.

**Why it is needed.** Broad permissions are convenient until an identity is compromised. Then every permission becomes the attacker’s.

<a id="sec_19_2_2"></a>

### 19.2.2 Roles in a Solution Design

**Definition.** Roles in a solution design are the defined sets of permissions for the people and workloads of a solution.

**Purpose.** They make access part of the design instead of an afterthought.

**What it includes.** Deployment pipeline role. Operator role. Read-only role. Workload roles per service. Data access roles. A matrix of roles and actions in the design.

**Why it is needed.** A design that lists roles and their permissions can be reviewed. One that says “admins” cannot.

<a id="sec_19_2_3"></a>

### 19.2.3 Boundaries and Guardrails

**Definition.** Boundaries and guardrails limit what any identity in an account can do, regardless of its own permissions.

**Purpose.** They stop the most dangerous actions even when a role is too broad.

**What it includes.** Organization-level rules, each a <span data-term="guardrail">guardrail</span>, that deny disabling logs, leaving approved regions or changing the landing zone. Permission boundaries for roles created by teams. Deny rules for identity and network administration in solution accounts. Guardrails as code (the *Enterprise Cloud Strategy Handbook*, <a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a> (Landing Zones, Identity and Guardrails)).

**Why it is needed.** Guardrails are the safety net under least privilege. They cannot be removed by a compromised role inside the account.

<a id="sec_19_2_4"></a>

### 19.2.4 Just-in-Time Elevation

**Definition.** Just-in-time elevation grants administrative permissions for a limited time after a request and approval.

**Purpose.** It removes standing administrative access.

**What it includes.** Requests linked to tickets or incidents. Approval by another person for production. Time limits of hours. Logs and session recording. Automatic removal.

**Why it is needed.** Standing administrator rights are the main prize for attackers. Elevation on request leaves nothing to steal most of the time. The *Security Architecture Handbook*, [Chapter 7](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch07-authorization-and-access-governance.md#sec-authorization-access-governance) (Authorization and Access Governance), describes the controls.

<a id="sec_19_2_5"></a>

### 19.2.5 Reviewing Permissions

**Definition.** Reviewing permissions compares what identities can do with what they actually do, and removes the difference.

**Purpose.** It keeps permissions from growing over time.

**What it includes.** Reports of unused permissions per role. Quarterly reviews for production. Automated removal of permissions unused for a set period. Reviews after incidents and changes.

**Why it is needed.** Permissions are added for each new need and rarely removed. Without reviews, least privilege decays within a year.

**Example.** The order platform defined four human and pipeline roles: pipeline, operator, read-only and break-glass. Each service also had one workload role. Production changes went through the pipeline; operators elevated for incidents only.

> [!WARNING]
>
> ### Common Pitfall
>
> The pipeline with owner rights. A deployment pipeline runs with owner rights on the production account for convenience. An attacker who compromises a build dependency can do anything in production. Scope pipeline roles to what deployments change.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how engineers get production write access.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Through the pipeline only; elevation for incidents | Tier 1 solutions | Strong control; incident process needed |
> | Standing operator roles with logging | Small teams, lower tiers | Convenient; standing access risk |
> | Shared administrator account | Never | Simple; no accountability |

*Developed as a case:* [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html).

<a id="sec-private-by-default"></a>

## 19.3 Private by Default

Exposure is a choice. This section describes how designs keep services private unless they must be public. <a href="#fig-19-3">Figure 19.3</a> shows one designed entry and everything else private.



<a id="fig-19-3"></a>

![Private by default: one designed entry, everything else private](../../assets/diagrams/rendered/ch19-private.png)

*Figure 19.3: Private by default: one designed entry, everything else private*



<a id="sec_19_3_1"></a>

### 19.3.1 Private by Default

**Definition.** Private by default means services and resources have no public exposure unless the design requires it and provides a controlled entry.

**Purpose.** It reduces the attack surface to designed entry points.

**What it includes.** Private subnets for workloads. Private endpoints for managed services (Chapter 11). Public access disabled by guardrails. Public entry only through edge and gateways (Chapters <a href="ch12-load-balancing.md#sec-traffic-management">12</a> and 13). Administrative access through zero trust access, not public addresses.

**Why it is needed.** Many cloud services are public by default. Each public default left in place is a door that attackers scan for daily.

<a id="sec_19_3_2"></a>

### 19.3.2 Designed Entry Points

**Definition.** Designed entry points are the few, reviewed places where traffic from outside reaches a solution.

**Purpose.** They concentrate protection where it is needed.

**What it includes.** Edge services with web firewall and DDoS protection. API gateways. Partner connectivity. Each entry with an owner, controls and logs. A list of entry points in the design.

**Why it is needed.** A solution with three entry points can protect them well. One with thirty cannot.

<a id="sec_19_3_3"></a>

### 19.3.3 Guardrails Against Exposure

**Definition.** Guardrails against exposure are policies that prevent or detect public resources.

**Purpose.** They catch mistakes before attackers do.

**What it includes.** Preventive rules against public storage, public databases and public addresses on instances. Detective rules for exceptions. Exceptions with owners and end dates. Scans from outside.

**Why it is needed.** A single public storage bucket can expose millions of records. Guardrails make that mistake hard to make.

<a id="sec_19_3_4"></a>

### 19.3.4 Egress as Part of Exposure

**Definition.** Egress as part of exposure recognizes that outbound paths can carry data out as easily as inbound paths bring attackers in.

**Purpose.** It completes the private-by-default design.

**What it includes.** Egress through controlled gateways. Allow lists per solution (<a href="ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a>). Private connectivity to providers. Monitoring of unusual outbound volumes.

**Why it is needed.** An attacker inside a private network still needs a way out. Controlled egress narrows it.

<a id="sec_19_3_5"></a>

### 19.3.5 Exceptions and Their Review

**Definition.** Exceptions and their review manage the cases where private by default cannot be followed.

**Purpose.** They keep exceptions visible and temporary.

**What it includes.** Requests with reasons and compensating controls. Approval by security. End dates. Reviews at expiry. Reports of open exceptions.

**Why it is needed.** Exceptions without end dates become permanent. Reviews either close them or renew them consciously.

**Example.** The retailer’s landing zone guardrails blocked public storage, public databases and public addresses on instances in all solution accounts. Public entry went only through the edge provider and the API gateway.

<a id="sec_19_3_6"></a>

### 19.3.6 Security Logs from the Infrastructure

**Definition.** Infrastructure security logging is the design of the audit, flow and platform logs that detection and investigation need.

**Purpose.** It lets security teams see misuse of accounts, networks and clusters.

**What it includes.** Control plane audit logs of every account. Network flow logs at hubs and sensitive subnets. Kubernetes audit events. Posture findings for misconfigured resources. Delivery to a separate security account, with retention set by policy.

**Why it is needed.** Logs kept in the account they describe can be deleted by an attacker who controls it. The *Detection and Incident Response Handbook*, [Chapter 5](https://github.com/cesarcastrocuba/handbook-detection-response/blob/read/manuscript/chapters/ch05-security-telemetry-architecture.md#sec-security-telemetry-architecture) (Security Telemetry Architecture), describes how detection uses them.

**Example.** The order platform’s accounts sent audit logs, hub flow logs and cluster audit events to the security account. The detection team kept them for one year.

<a id="sec_19_3_7"></a>

### 19.3.7 Trusted Images and Admission

**Definition.** Image admission is the control that lets clusters run only container images from approved registries, built and signed by approved pipelines.

**Purpose.** It stops unknown or altered software from reaching production.

**What it includes.** Approved registries per environment. Signatures from the build pipeline. Admission policies that check registry and signature. Scans of base images. Exceptions with end dates.

**Why it is needed.** A cluster that runs any image trusts every registry on the internet. The *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security), covers the controls in depth.

**Example.** From year 2, production clusters admitted only signed images. After the month 27 rebuild exercise, they also admitted images only from approved registries (<a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> The debugging address. An engineer gives a database a public address for an hour to debug from home. It stays public for six months. Block public addresses by guardrail and use zero trust access.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how an administrative interface is reached.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Zero trust access with elevation | Most cases | No public exposure; access service needed |
> | Bastion service in a private network | Interim | Narrow exposure; bastion to maintain |
> | Public address with allow list | Never for production | Simple; exposed |

<a id="sec-encryption-and-keys"></a>

## 19.4 Encryption and Keys in Infrastructure

Encryption is standard in the cloud; key management is where designs differ. This section describes the choices. <a href="#fig-19-4">Figure 19.4</a> shows data keys encrypted by master keys held in a key service.



<a id="fig-19-4"></a>

![Envelope encryption: data keys encrypted by master keys in a key service](../../assets/diagrams/rendered/ch19-keys.png)

*Figure 19.4: Envelope encryption: data keys encrypted by master keys in a key service*



<a id="sec_19_4_1"></a>

### 19.4.1 Encryption at Rest and in Transit

**Definition.** Encryption at rest protects stored data; encryption in transit protects data moving between components.

**Purpose.** It protects data from theft of media and interception of traffic.

**What it includes.** Storage and database encryption, on by default in most services. TLS for all traffic, including inside networks. Mutual TLS between services (<a href="ch14-service-to-service-networking.md#sec-service-networking">Chapter 14</a>). Guardrails that deny unencrypted connections.

**Why it is needed.** Encryption at rest is now standard. Encryption in transit inside networks is where gaps remain.

<a id="sec_19_4_2"></a>

### 19.4.2 Key Management Choices

**Definition.** Key management choices decide who creates, holds and controls the keys that protect data.

**Purpose.** They set who can decrypt data, including the provider.

**What it includes.** Provider-managed keys. Customer-managed keys in the provider’s key service. Keys in hardware security modules. Keys held outside the provider for sovereignty needs. Policies on key use and rotation. Guidance on key management is given in <span data-source="nist-sp-800-57p1">NIST SP 800-57 Part 1</span>.

**Why it is needed.** Customer-managed keys let the enterprise control and audit access and revoke it. External keys add control and add an availability dependency.

<a id="sec_19_4_3"></a>

### 19.4.3 Envelope Encryption

**Definition.** <span data-term="envelope-encryption">Envelope encryption</span> encrypts data with a data key and encrypts the data key with a master key held in a key service.

**Purpose.** It allows fast encryption of large data while master keys stay protected.

**What it includes.** Data keys per resource or object. Master keys in a key service or hardware module. Rotation of master keys without re-encrypting all data. Logs of every master key use.

**Why it is needed.** Envelope encryption is how cloud services encrypt at scale. Designs choose where master keys live and who may use them.

<a id="sec_19_4_4"></a>

### 19.4.4 Keys and Recovery

**Definition.** Keys and recovery cover the availability of keys in recovery regions and vaults.

**Purpose.** They prevent recoveries that fail because data cannot be decrypted.

**What it includes.** Keys replicated to the recovery region. Vault keys separate from production keys. Key administrators separate from data administrators. Tests that decrypt restored data.

**Why it is needed.** Encrypted backups without their keys are lost data. Key recovery belongs in every recovery test.

<a id="sec_19_4_5"></a>

### 19.4.5 Secrets Management

**Definition.** Secrets management stores, rotates and delivers credentials that cannot be replaced by identities, such as partner API keys and database passwords.

**Purpose.** It removes secrets from code and configuration.

**What it includes.** A secrets store per environment. Automatic rotation where supported. Delivery to workloads at run time. Access logs. Detection of secrets in repositories.

**Why it is needed.** Some secrets remain even with workload identities. A secrets store keeps them out of code and rotates them.

<a id="tbl-19-1"></a>



Table 19.1: Market examples of cloud key services and secrets stores (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Cloud key services | <span data-product="aws-kms">AWS Key Management Service</span>, <span data-product="azure-key-vault">Azure Key Vault</span>, <span data-product="google-cloud-kms">Cloud KMS</span> | Hardware protection, external key options and integration with services differ |
| Secrets stores | <span data-product="aws-secrets-manager">AWS Secrets Manager</span>, <span data-product="hashicorp-vault">HashiCorp Vault</span>, <span data-product="openbao">OpenBao</span>, <span data-product="google-secret-manager">Secret Manager</span> | Portability, rotation features and licensing differ |



Examples, not recommendations; names and offers change, so check the provider’s current documentation.

**Example.** The retailer used customer-managed keys for tier 1 data, replicated to the second EU region. The recovery vault had its own keys and administrators (<a href="ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> The key that stayed behind. A database is replicated to the recovery region, but its customer-managed key exists only in the primary region. The replica cannot be read after failover. Replicate keys with data and test decryption.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide who holds the master keys for tier 1 data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Customer-managed keys in the provider’s key service | Most tier 1 data | Control and audit; key policies to manage |
> | External keys outside the provider | Sovereignty requirements | Maximum control; availability dependency |
> | Provider-managed keys | Lower tiers | No effort; less control |

<a id="sec-agent-permissions"></a>

## 19.5 Permissions of Agents that Touch Cloud Accounts

AI agents increasingly diagnose and change infrastructure. This section describes how to give them permissions safely. <a href="#fig-19-5">Figure 19.5</a> lets agents read widely, act through designed actions and ask approval for what matters.



<a id="fig-19-5"></a>

![Agent permissions: read widely, act through designed actions, approve what matters](../../assets/diagrams/rendered/ch19-agentperm.png)

*Figure 19.5: Agent permissions: read widely, act through designed actions, approve what matters*



<a id="sec_19_5_1"></a>

### 19.5.1 Agents in Infrastructure Operations

**Definition.** Agents in infrastructure operations are AI agents that read telemetry and configuration and may take actions in accounts and clusters.

**Purpose.** They speed up diagnosis and routine fixes.

**What it includes.** Diagnostic agents that read logs, metrics and configuration. Remediation agents that restart, scale or roll back. Agents that propose infrastructure code changes. Agents that answer questions about the estate.

**Why it is needed.** Agents can diagnose faster than people and work at night. They can also act faster than people can notice mistakes.

<a id="sec_19_5_2"></a>

### 19.5.2 Designed Actions

**Definition.** Designed actions are a small set of allowed operations that agents can request, implemented by a service that checks and executes them.

**Purpose.** They limit agents to operations the design has considered.

**What it includes.** An actions service with operations such as restart, scale within limits and roll back. Parameters checked against limits. No general cloud or cluster permissions for the agent. Dry runs and previews.

**Why it is needed.** An agent with general permissions can do anything its model decides. An agent with designed actions can only do what the designers allowed.

<a id="sec_19_5_3"></a>

### 19.5.3 Approvals and Blast Radius

**Definition.** Approvals and blast radius set which agent actions need human approval, based on what they could affect.

**Purpose.** They keep people in control of changes that matter.

**What it includes.** Automatic execution in non-production. Approval for production actions above a threshold. Limits on actions per hour. Stop controls for operators. The *Enterprise AI Governance Handbook* describes agent mandates.

**Why it is needed.** A restart of one pod is small; scaling down a node pool is not. Thresholds based on blast radius let agents handle small fixes and leave large ones to people.

<a id="sec_19_5_4"></a>

### 19.5.4 Separation from Human Groups

**Definition.** Separation from human groups keeps agent identities out of the groups and roles that people use.

**Purpose.** It prevents agents from inheriting broad human permissions.

**What it includes.** Dedicated roles for agents. No membership in engineering or administrator groups. Deny rules for identity, network, key and guardrail administration. Checks in pipelines that reject agents in human groups.

**Why it is needed.** Groups accumulate permissions over years. An agent added to a group for convenience inherits all of them.

<a id="sec_19_5_5"></a>

### 19.5.5 Auditing Agent Actions

**Definition.** Auditing agent actions records every action with the agent, its request, its reasoning summary and its result.

**Purpose.** It allows review, learning and accountability.

**What it includes.** Logs that link actions to agent identity and triggering alert or request. Summaries of the agent’s reasoning. Results and rollbacks. Regular reviews of agent actions. Alerts on denied actions. The *AI Systems Architecture Handbook*, [Chapter 10](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch10-agent-architecture-patterns.md#sec-agent-patterns) (Agent Architecture Patterns), describes agent designs.

**Why it is needed.** When an agent’s action causes a problem, the log is the only way to understand why. Denied actions are signals of a mandate that is too wide or a prompt that went wrong.

**Example.** The retailer’s read-only diagnostic agent ran from year 2 (<a href="ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">Chapter 8</a>). It read telemetry and configuration and could not change anything.

> [!WARNING]
>
> ### Common Pitfall
>
> The agent in the admin group. A team adds its agent to the platform engineers’ group to save time. The agent fixes a failing check by deleting a security rule. Give agents their own narrow roles.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Decide how a remediation agent changes production.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Designed actions with approval above a threshold | Most cases | Controlled and fast for small fixes; actions to build |
> | Designed actions, all automatic | Mature, low-risk actions only | Fastest; trust in limits |
> | General permissions with logging | Never for production | Flexible; unbounded risk |

*Developed as a case:* [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html).

<a id="sec-least-privilege-agents"></a>

## 19.6 Worked Example — Least Privilege for a Platform with Agents

**Context and constraints.** In year 3 the platform team wanted the diagnostic agent to fix common problems in shared clusters at night. Typical fixes were restarting stuck pods, scaling node pools within limits and rolling back a failed release. Production changes in tier 1 clusters needed a human decision.

**Approach.** The architect designed the agent’s access in layers.

<a id="tbl-19-2"></a>



Table 19.2: The retailer’s layered access design for the agent

| Layer | Design |
|:---|:---|
| Identity | One agent identity per environment; no membership in human groups |
| Read | Telemetry, cluster state and infrastructure code, no secrets |
| Actions | Six designed actions through an actions service, with limits |
| Approval | Automatic in staging; on-call approval in production for anything but single-pod restarts |
| Guardrails | Deny rules for identity, network policy, keys and landing zone resources |
| Audit | Every action logged with alert, reasoning summary and result |



**Decisions.** The agent had no direct write permissions in any account. The actions service ran with the narrow permissions each action needed. <a href="#fig-19-6">Figure 19.6</a> shows the platform agents’ permissions and the inherited one found in staging.



<a id="fig-19-6"></a>

![Least privilege for platform agents. Dashed arrows: the inherited permission found in staging and its fix](../../assets/diagrams/rendered/ch19-agentcase.png)

*Figure 19.6: Least privilege for platform agents. Dashed arrows: the inherited permission found in staging and its fix*



**Failure scenario.** In the staging trial, a health check failed after a network policy change. The agent deleted the network policy, and the check passed. Its staging identity had been added to the platform engineers’ group during set-up, which gave it network policy rights outside the actions service. The deny rules were attached only to the production agent identity.

**Outcome.** The agent identity left the group and kept only its own role. Deny rules for network policies, identities, keys and landing zone resources applied to every agent identity. A pipeline check rejected any agent identity in a human group. In production, the agent handled about 30 % of night-time cluster alerts within three months. Every action was logged, and on-call engineers approved about one action per night.

> [!NOTE]
>
> ### Review Checklist — Identity, Access and Security by Design
>
> - □ People, workloads and agents each have their own identities from trusted sources.
> - □ Workloads use workload identities; stored keys are exceptions with rotation.
> - □ Roles are defined per task in the design, with just-in-time elevation for admin work.
> - □ Guardrails deny dangerous actions regardless of role permissions.
> - □ Services are private by default, with a short list of designed entry points.
> - □ Keys for tier 1 data are customer-managed, replicated and tested in recovery.
> - □ Agents act through designed actions, with approval for changes above a threshold.
> - □ Agent identities are never members of human groups, and every action is logged.

*Developed as a case:* [Mutual TLS for 38 services without a release freeze, and a night-time agent that may only do six things](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/mesh-and-agents/index.html).

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- Every actor needs its own identity; workload identities remove stored keys.
- Least privilege works with roles per task, guardrails above them and elevation on request.
- Private by default leaves a few designed entry points to protect well.
- Key management decides who can decrypt data, including during recovery.
- Agents get narrow designed actions, approvals by blast radius and their own identities.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  How many long-lived keys do your workloads still use?
2.  Who has standing administrative access to your production accounts?
3.  Which of your resources are public, and which of them need to be?
4.  Could you decrypt your backups in the recovery region today?
5.  What permissions do your agents have, and where did they come from?

<a id="sec_19_8"></a>

## 19.8 Further Reading

- *Security Architecture Handbook*, [Chapter 6](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch06-identity-architecture.md#sec-identity-architecture) (Identity Architecture): enterprise identity design.
- *Security Architecture Handbook*, [Chapter 12](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch12-cloud-security-architecture.md#sec-cloud-security-architecture) (Cloud Security Architecture): cloud security controls.
- *Security Architecture Handbook*, [Chapter 13](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch13-platform-and-workload-security.md#sec-platform-workload-security) (Platform and Workload Security): platform and workload protection.
- <span data-source="nist-sp-800-57p1">NIST SP 800-57 Part 1</span>: key management recommendations.

---

← [18. Cost-Aware Infrastructure Design](ch18-cost-aware-infrastructure.md) · [Contents](../../README.md) · [20. Migrating Workloads](ch20-migrating-workloads.md) →
