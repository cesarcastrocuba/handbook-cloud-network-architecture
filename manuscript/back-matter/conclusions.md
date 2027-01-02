← [23. Evolving Cloud Solutions](../chapters/ch23-evolving-cloud-solutions.md) · [Contents](../../README.md) · [Appendix A — Worked Solution Cases on the Reference Scenario](../appendices/appendix-a-worked-solution-cases.md) →

<a id="sec_conclusions"></a>

# Conclusions

This handbook has followed the infrastructure of solutions from requirements to retirement. Its chapters describe many choices, but a few principles recur in all of them.

<a id="B_sec_principles_manuscript_b_a699c999e1"></a>

## Principles

1.  **Requirements with numbers.** Availability, recovery, latency, capacity and cost targets are stated with numbers and conditions, and each has a test (Chapters <a href="../chapters/ch02-infrastructure-requirements.md#sec-infrastructure-requirements">2</a> and <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">17</a>).
2.  **References before invention.** Reference designs and well-architected reviews carry the enterprise’s experience; deviations are recorded decisions (<a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">Chapter 4</a>).
3.  **The workload chooses the platform.** Compute and storage follow load patterns, state and constraints, from a short list of approved platforms (Chapters <a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">5</a>–<a href="../chapters/ch07-storage-and-stateful-workloads.md#sec-storage-and-state">7</a>).
4.  **Isolation by default for agents.** Code written by agents runs in sandboxes, and agents act through designed actions with their own identities (Chapters <a href="../chapters/ch08-infrastructure-for-ai-accelerators-and-agent-sandboxes.md#sec-ai-infrastructure">8</a> and <a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a>).
5.  **Names, paths and limits are design.** Address ranges, DNS, egress, ports and quotas are decided early, because they fail late and loudly (Chapters <a href="../chapters/ch10-virtual-and-data-centre-network-design.md#sec-virtual-and-dc-networks">10</a>, <a href="../chapters/ch11-connectivity-patterns.md#sec-connectivity-patterns">11</a> and <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-performance-capacity">17</a>).
6.  **Private by default.** Services have no public exposure except through a few designed entry points, and origins accept traffic only from them (Chapters <a href="../chapters/ch11-connectivity-patterns.md#sec-connectivity-patterns">11</a>, <a href="../chapters/ch13-dns-cdn-and-edge.md#sec-edge-delivery">13</a> and <a href="../chapters/ch19-identity-access-and-security.md#sec-security-by-design">19</a>).
7.  **Failure domains are traced, not assumed.** Every component and dependency is placed across zones with capacity to spare, and tests remove zones regularly (<a href="../chapters/ch15-availability-and-multi-zone.md#sec-availability-design">Chapter 15</a>).
8.  **Recovery is tested end to end.** Failover moves identity, DNS, traffic and data together; rebuilds come from a vault that production cannot touch (<a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">Chapter 16</a>).
9.  **Cost per unit.** Unit costs and the data paths behind transfer charges are part of the design review (<a href="../chapters/ch18-cost-aware-infrastructure.md#sec-cost-aware-design">Chapter 18</a>).
10. **Documents generated from reality.** Views of what exists come from code, accounts and flows, and drift is reported (<a href="../chapters/ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a>).
11. **Small steps over big rewrites.** Solutions modernize, retire and adopt new services through staged changes and trials with exit criteria (Chapters <a href="../chapters/ch20-migrating-workloads.md#sec-workload-migration">20</a> and <a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">23</a>).

<a id="B_sec_what_the_reference_reta_8fe2994034"></a>

## What the Reference Retailer Learned

The order platform appeared in most chapters. In year 1 it was designed in six weeks, with six views and 31 decision records. Its first regional failover took 5 hours 40 minutes against a 4-hour target. In year 1 a load test stopped at three quarters of the Black Friday plan because pods ran out of addresses. A zone power problem stopped card payments for 38 minutes because payment egress used one zone. A cache key with tracking tags cut the image hit ratio to 61 %. Each failure led to a rule.

In year 3 the same platform carried the busiest week of the year with checkout at 620 ms, moved to the second region during a real outage, and was rebuilt from the vault in 22 hours in an exercise. Its last virtual machines were retired in month 34. None of this came from one design. It came from designs that were tested, measured and corrected.

<a id="B_sec_where_to_go_next_manusc_216014c89f"></a>

## Where to Go Next

Readers who set the enterprise direction for providers, landing zones and networks continue with the *Enterprise Cloud Strategy Handbook*. Readers who build the designs in code, clusters and networks continue with the *Infrastructure Engineering Handbook*. The security, data and AI books go deeper on the controls, stores and models that run on this infrastructure.

---

← [23. Evolving Cloud Solutions](../chapters/ch23-evolving-cloud-solutions.md) · [Contents](../../README.md) · [Appendix A — Worked Solution Cases on the Reference Scenario](../appendices/appendix-a-worked-solution-cases.md) →
