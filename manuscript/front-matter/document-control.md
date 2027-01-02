[Contents](../../README.md) · [Introduction](introduction.md) →

<a id="sec_document_control"></a>

# Document Control

<a id="tbl-0-1"></a>



Table 0.1: Document control

| Field | Value |
|:---|:---|
| Title | Cloud and Network Architecture Handbook |
| Subtitle | Compute, Connectivity and Resilience |
| Author | Franz César Castro Cuba |
| Approver and maintainer | Franz César Castro Cuba |
| Version | 1.1.0 |
| Status | Released |
| Date | January 2027 |
| Language | English |
| License | Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0) |
| Scope | The Cloud and Network Architect Role, Chapters <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a>–<a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">23</a>, Conclusions, Appendices <a href="../appendices/appendix-a-worked-solution-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">I</a> and References |
| Companion works | The architecture, security, AI and data trilogies, and the sibling books of this series, *Enterprise Cloud Strategy Handbook* and *Infrastructure Engineering Handbook*; all are cross-referenced rather than repeated |
| Review cycle | At least every six months, and whenever a referenced standard or provider service changes materially |



<a id="B_sec_version_history_manuscr_812837511f"></a>

#### Version History

<a id="tbl-0-2"></a>



Table 0.2: Version history

| Version | Date | Summary of changes |
|:---|:---|:---|
| 1.1.0 | January 2027 | Figures and study edition: The 138 figures share one book look (grey boxes, one blue key box, bold titles over grey detail, text drawn at about 9 pt, which prints smaller where a wide figure is scaled to the page width); 41 are drawn as DiagramForge types such as steps, bands, cycles, funnels and pyramids, and 105 figures that only repeated headings now carry the facts of their sections. Each figure is introduced by a sentence that says what it shows. The 49 chapter tables are numbered with their titles below. Each chapter has a full-page reference card, a practice box, and the book gains a study page, role paths and <a href="../appendices/appendix-i-answers-to-the-review-questions.md#sec_app_i">Appendix I</a> with answers to the 115 review questions. Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a> and <a href="../appendices/appendix-f-decision-catalog.md#sec_app_f">F</a> are generated from the chapters, and every pattern points to the section that discusses it. Sources, terms and market tables are linked to the shared library and checked at their origin: ISO/IEC 19941 is cited as ISO/IEC 19941-1:2026. <a href="../chapters/ch17-performance-capacity-and-observability.md#sec-sizing-and-load-models">Section 17.1</a> gives the year-2 Black Friday planning figure as 190,000 orders. Release files carry a GitHub origin seal. |
| 1.0.4 | December 2026 | Corrections from the review of 30 December 2026: <a href="../chapters/ch22-documenting-infrastructure.md#sec-documenting-infrastructure">Chapter 22</a> views named as the six views of <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>, viewpoints, template items, generator rows and the NAT sentence; load balancer pool behaviours, 429 responses, HTTP/3 and the standby scaling step (<a href="../chapters/ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>); load testing cross-reference (<a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>). |
| 1.0.3 | December 2026 | Shared library refreshed after the review of 2026-12-29: corrected source records (titles, editions, years and citations) and glossary definitions are taken into the references, the further reading and the glossary. |
| 1.0.2 | December 2026 | Corrections from the review of 29 December 2026: one set of six views (Chapters <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a> and <a href="../chapters/ch22-documenting-infrastructure.md#sec-documenting-infrastructure">22</a>), dated network hubs, search virtual machines and Black Friday figures, edge TLS, draining and retry wording (<a href="../chapters/ch12-load-balancing.md#sec-traffic-management">Chapter 12</a>), and worked examples aligned with the sister books. Figures <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#fig-1-6">1.6</a>, <a href="../chapters/ch05-choosing-compute.md#fig-5-6">5.6</a>, <a href="../chapters/ch22-documenting-infrastructure.md#fig-22-1">22.1</a> and <a href="../chapters/ch22-documenting-infrastructure.md#fig-22-2">22.2</a> redrawn. |
| 1.0.1 | December 2026 | Corrections from the worked cases: the order database moved in month 9 and the old virtual machines were switched off in month 11 (<a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">Chapter 1</a>); the review of month 19 cut the standby cluster to a third (Chapters <a href="../chapters/ch04-reference-architectures-and-well-architected-reviews.md#sec-reference-and-reviews">4</a>, <a href="../chapters/ch12-load-balancing.md#sec-traffic-management">12</a> and <a href="../chapters/ch16-disaster-recovery-and-multi-region.md#sec-disaster-recovery">16</a>); the sandboxed runtime counts as a platform (<a href="../chapters/ch05-choosing-compute.md#sec-choosing-compute">Chapter 5</a>); default-deny namespaces from year 2 (<a href="../chapters/ch06-kubernetes-platform-architecture.md#sec-kubernetes-platform">Chapter 6</a>). The term change data capture is recorded in the library lock. Cross-book links locked to the current editions. |
| 1.0.0 | December 2026 | First edition: front matter, Chapters <a href="../chapters/ch01-cloud-and-network-architecture-foundations.md#sec-foundations">1</a>–<a href="../chapters/ch23-evolving-cloud-solutions.md#sec-evolving-solutions">23</a> in five parts, Conclusions, Appendices <a href="../appendices/appendix-a-worked-solution-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a> and References, written to the standard handbook profile with the omnichannel retailer reference scenario |



<a id="B_sec_maintenance_and_contrib_3ec98f394d"></a>

#### Maintenance and Contributions

The handbook follows a single-maintainer model: the maintainer is the author and final approver of all changes. Substantive changes, including the maintainer’s own, also require an independent review record before approval. The reviewer must not be the author.

- **Minor corrections**, such as typographical errors, broken references and formatting, are integrated directly.
- **Substantive changes** are published as proposals open for comments and are reviewed independently before approval.
- **Contributions** from cloud, network and platform practitioners are welcome as proposals with a short rationale and supporting sources. They are accepted under the same CC BY-SA 4.0 license.

Each release is recorded in the version history. A minor version adds or corrects content without changing the structure. A major version changes the structure or the reference scenario.

Statements that depend on a standard, specification or provider service name it, so that they can be rechecked when it changes. Cloud services, their limits and their prices change within months. The text reflects the state of December 2026, which includes:

- The three large providers’ well-architected frameworks in their December 2026 versions.
- The Kubernetes Gateway API as the standard for cluster traffic entry, and the end of life of some widely used ingress controllers.
- Sidecarless service mesh modes and eBPF-based network plugins as common choices for cluster networking.
- Managed agent runtimes and sandboxes for code generated by AI agents.
- Market examples of products and services in dated tables, each marked “as of December 2026”.

<a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> lists every standard, framework and specification with the chapters that use it.

<a id="B_sec_authenticity_of_this_ed_f96d9d071a"></a>

#### Authenticity of This Edition

Every file of a released edition (PDF, Word, EPUB, Markdown, the HTML and source archives and their checksums) carries an origin seal: a build-provenance attestation that GitHub records when the release workflow builds the file from the repository’s commit. The seal shows that the file came from the book’s repository and has not been changed since. To check a downloaded file, run `gh attestation verify book.pdf --repo cesarcastrocuba/handbook-cloud-network-architecture` with the GitHub CLI; the checksums in `SHA256SUMS.txt` check the bytes without it. The seal proves origin and integrity; it is not a legal signature and does not restrict copying, which the licence below allows.

<a id="B_sec_license_and_usage_notic_7443dd232c"></a>

#### License and Usage Notice

© 2026 Franz César Castro Cuba. This work is licensed under the Creative Commons Attribution-ShareAlike 4.0 International License (CC BY-SA 4.0). It may be shared and adapted, including commercially, provided that appropriate credit is given and adaptations are distributed under the same license. License text: creativecommons.org/licenses/by-sa/4.0. Code samples and build scripts in the repository are licensed under the MIT License.

This handbook is a professional reference. It is not legal, regulatory, audit or contractual advice. Numeric targets and examples are illustrative and describe a fictitious company. Standards, frameworks, bodies of knowledge and product names cited are the property of their respective owners. Products appear only as labelled examples in dated tables, never as recommendations. ISO and IEC standards are the property of their publishers.

---

[Contents](../../README.md) · [Introduction](introduction.md) →
