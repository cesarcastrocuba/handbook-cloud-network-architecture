← [Appendix A — Worked Solution Cases on the Reference Scenario](appendix-a-worked-solution-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — Solution Infrastructure Artifact Templates

These templates turn the decisions of the chapters into records that can be reviewed, versioned and found again. Each is short on purpose: one to three pages. Keep them in the solution’s repository, with an owner and a review date. Fields marked as required are the minimum for a review (<a href="appendix-d-review-checklist.md#sec_app_d">Appendix D</a>).

<a id="tbl-b-1"></a>



Table B.1: Artifacts of solution infrastructure design

| Artifact | Purpose | Main chapters |
|:---|:---|:---|
| Infrastructure requirements | The measurable targets of one solution | 2 |
| Responsibility matrix | Who does what for each managed service | 3 |
| Compute and storage choice | The platform for each component and why | 5–7 |
| Network design | Networks, ranges, paths and entry points | 10–13 |
| Recovery design | Objectives, topology, replication and tests | 16 |
| Load model and capacity plan | Load per business event and capacity at peak | 17 |
| Cost model | Cost drivers, unit cost and data paths | 18 |
| Role and permission matrix | Identities, roles and actions, agents included | 19 |
| Cutover runbook | Steps, owners, point of no return and rollback | 20 |
| Retirement plan | Stages, dependents and clean-up | 23 |



<a id="sec_b_1"></a>

## B.1 Infrastructure Requirements

<a id="tbl-b-2"></a>



Table B.2: Template for infrastructure requirements

| Field | Content |
|:---|:---|
| Solution and tier (required) | Name, owner, enterprise tier |
| Availability target (required) | Percentage per month, definition of usable, exclusions |
| Recovery objectives (required) | RPO and RTO per scenario: zone, region, destructive attack |
| Performance targets | Latency percentiles per function, latency budget per hop |
| Load | Business volumes, peak factors, growth |
| Data and residency | Data classes, permitted locations |
| Edge and offline | Functions that must work without the network, and for how long |
| Cost target | Unit cost per business event |
| Tests | The test that proves each target, and its cadence |



<a id="sec_b_2"></a>

## B.2 Responsibility Matrix

<a id="tbl-b-3"></a>



Table B.3: Template for a responsibility matrix

| Field | Content |
|:---|:---|
| Service | Each managed service and platform the solution uses |
| Tasks | Patching, scaling, backup, restore testing, monitoring, access, keys |
| Owner per cell (required) | Provider, platform team or solution team; no empty cells |
| Evidence | Where each task is shown to happen |



<a id="sec_b_3"></a>

## B.3 Compute and Storage Choice

<a id="tbl-b-4"></a>



Table B.4: Template for a compute and storage choice

| Field | Content |
|:---|:---|
| Component | Name and function |
| Load pattern and state | Steady, spiky or batch; stateless or stateful |
| Platform chosen (required) | From the approved list, with the reason |
| Storage and data store | Class, engine, replication and backup |
| Limits | Quotas, sizes and capacity that may constrain it |
| Alternatives considered | With the reason each was rejected |
| Decision record | Link |



<a id="sec_b_4"></a>

## B.4 Network Design

<a id="tbl-b-5"></a>



Table B.5: Template for a network design

| Field | Content |
|:---|:---|
| Networks and ranges (required) | Per account, region and zone; pod and service ranges |
| Connectivity | Hub attachments, peering, private endpoints, links |
| Entry points (required) | Public and partner entries, with protection and owners |
| DNS | Public and private zones, split names, resolver paths per region |
| Service networking | Network policies, mesh, egress allow lists |
| Main flows | With daily volumes and charges |



<a id="sec_b_5"></a>

## B.5 Recovery Design

<a id="tbl-b-6"></a>



Table B.6: Template for a recovery design

| Field | Content |
|:---|:---|
| Objectives per scenario (required) | Zone, region, destructive attack, provider exit |
| Topology per component | Active-active, warm standby, pilot light, backup and restore |
| Data stores | Replication or rebuild decision for each, with lag at peak |
| Dependencies in the recovery region | Identity, DNS, certificates, keys, partner allow lists |
| Vault contents | Code, images, data, keys and pipelines for a rebuild |
| Tests (required) | Restore, failover and rebuild cadence; last results |



<a id="sec_b_6"></a>

## B.6 Load Model and Capacity Plan

<a id="tbl-b-7"></a>



Table B.7: Template for a load model and capacity plan

| Field | Content |
|:---|:---|
| Business events | Orders, visits, messages, with volumes |
| Load per event | Calls, writes and bytes per component |
| Peak and headroom (required) | Peak factor, zone loss, forecast margin |
| Capacity per component | Instances, database size, connections, ports |
| Scaling | Signals, speed, scheduled scaling for known events |
| Load test | Scope, external paths included, last result |



<a id="sec_b_7"></a>

## B.7 Cost Model

<a id="tbl-b-8"></a>



Table B.8: Template for a cost model

| Field | Content |
|:---|:---|
| Unit and target (required) | Business unit and target cost per unit |
| Top cost drivers | Three to five, with monthly estimates |
| Data paths | Flows that cause transfer or processing charges |
| Commitments | Baseline covered and coverage target |
| Guardrails and thresholds | Approval thresholds for cost changes |



<a id="sec_b_8"></a>

## B.8 Role and Permission Matrix

<a id="tbl-b-9"></a>



Table B.9: Template for a role and permission matrix

| Field | Content |
|:---|:---|
| Identity | Person group, workload or agent |
| Role and permissions (required) | Actions and resources, scoped |
| Elevation | Just-in-time rules and approvers |
| Agent actions | Designed actions, limits and approval thresholds |
| Guardrails | Deny rules that apply regardless of role |
| Review | Last review date and unused permissions removed |



<a id="sec_b_9"></a>

## B.9 Cutover Runbook

<a id="tbl-b-10"></a>



Table B.10: Template for a cutover runbook

| Field | Content |
|:---|:---|
| Window and readiness (required) | Window, readiness criteria and go or no-go decision |
| Steps | Timed steps with owners and commands |
| Point of no return (required) | The step and the decision before it |
| Rollback | Criteria, steps and reverse replication |
| Callers | Checked against flow logs, by host and account |
| Communication | Notices, status channel and contacts |



<a id="sec_b_10"></a>

## B.10 Retirement Plan

<a id="tbl-b-11"></a>



Table B.11: Template for a retirement plan

| Field | Content |
|:---|:---|
| System and reason | What retires and why |
| Dependents (required) | Internal and external, from flows and contracts |
| Notices | Dates, and new addresses, certificates and protocols for partners |
| Stages | Read-only, stopped and removed dates |
| Clean-up | DNS, rules, routes, roles, monitoring, inventory, contracts |
| Data | Archive or deletion per retention rules |

---

← [Appendix A — Worked Solution Cases on the Reference Scenario](appendix-a-worked-solution-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
