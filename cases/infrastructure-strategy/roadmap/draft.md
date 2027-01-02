# Infrastructure Roadmap 2026-2028

*The roadmap appendix of the infrastructure strategy: from one owned data centre to none*

2027-03-30
<a id="sec-context_and_drivers"></a>

# Context and Drivers

This roadmap is the third appendix of Quillmere Retail Group's infrastructure strategy, beside the inventory summary and the standards catalogue. The strategy itself fits on four pages and one target diagram; the roadmap turns its five core decisions into programmes with dates and owners [1] [2].

The drivers are the business goals and three contract dates. The business wants online sales doubled, delivery reliability and stock availability, and IT cost per order cut by a fifth. NIS2 adds business continuity and disaster recovery; the board set an impact tolerance for each important business service [3]. The dates are harder: the cloud commitment renews in 2026, the store circuits contract ends at the end of 2027, and the data centre handover is due in June 2028, month 30 after the exit decision of December 2025 [2] [4] [5].

The roadmap has three anchors, as the network roadmap does: the end of the store WAN contract, the data centre exit in month 30 and the store kit rollout [6].

This document follows [TOGAF Standard, 10th Edition, ADM phases E and F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline_architecture"></a>

# Baseline Architecture

<a id="tbl-baseline"></a>**Table 1.** Baseline

| Area | Baseline, end of 2025 |
| :--- | :--- |
| Places | Owned primary data centre with three halls; colocation secondary site; primary cloud in two EU regions; second cloud for online analytics; 220 store back offices; about 40 SaaS suppliers [7] |
| Instances | About 1,900: 980 virtual machines and 210 physical servers in the data centre, 450 cloud instances, 260 store servers [8] |
| Workloads in public cloud | About 48% after wave 1, up from 35% [9] |
| Network | All hub roles in the data centre; stores on 20 Mbit/s private circuits without backup; one 1 Gbit/s interconnect to the primary cloud [10] [11] |
| Cloud accounts | 42 at the end of wave 1, including the 31 hand-built ones; new accounts in two to three weeks [12] |
| Spend | About EUR 41 million a year without staff [2] |

<a id="sec-target_architecture"></a>

# Target Architecture

The target for 2028 has about 75% of workloads in public cloud and no owned data centre. Colocation holds only systems with a retirement date. All stores run the standard kit, and recovery is tested for all 23 important-service applications [2].

<a id="tbl-target"></a>**Table 2.** Target place per application group [13]

| Application group | Applications | Target place |
| :--- | ---: | :--- |
| Customer-facing digital services | 41 | Public cloud, two EU regions |
| Core business systems | 23 | 9 SaaS, 11 public cloud, 3 colocation until the ERP is retired |
| Data and analytics | 19 | Public cloud next to the data platform |
| Store and warehouse systems | 12 | 7 at the edge, 5 in the cloud |
| Internal and supporting | 55 | 18 SaaS, 29 public cloud, 8 retired |

The colocation need after the exit is about 12 racks, in the existing colocation site, which also becomes the first network hub [13] [4].

<a id="sec-gap_analysis"></a>

# Gap Analysis

<a id="tbl-gaps"></a>**Table 3.** Gaps between baseline and target [2]

| Gap | From | To | Closed by |
| :--- | :--- | :--- | :--- |
| Workloads in the owned data centre | 980 virtual machines, 210 physical servers, 34 network and shared services | None | WP-04, WP-05, WP-09, WP-14, WP-16 |
| Store network | Private circuits through the data centre | Internet transport with cellular backup and local breakout | WP-08, WP-11 |
| Network hub | In the data centre | Two colocation metros, interconnects to two provider locations | WP-12 |
| Store servers | 260 servers of seven models | One standard kit with central updates | WP-07, WP-15 |
| Accounts | Built by hand | Vended from code | WP-06 |
| Exit | No tested exit for important services | Exit plans and a yearly restore test | WP-13 |
| Hypervisors | Three, one from the acquisition | One on premises | WP-03 |

<a id="sec-transition_plateaus"></a>

# Transition Plateaus

<a id="sec-plateau-t1"></a>

## T1 Foundations and first exits

By the end of 2026: the new commitment signed, every application placed, the colocation estate on one hypervisor, hall C emptied, wave 2 done, the landing zone rebuilt in code, the store kit proved in 12 stores and the 40 acquired stores on the new WAN [14] [15] [10]. The lease notice goes out in month 12, December 2026 [4].

<a id="sec-plateau-t2"></a>

## T2 Network and core moved

By the end of 2027: wave 3 done, every store on the new WAN before the old contract ends, the hubs in two colocation metros and hall B shut in month 24 [4] [11]. The second provider's analytics platform joins the primary provider in 2027 [16].

<a id="sec-plateau-t3"></a>

## T3 No owned data centre

By June 2028: wave 4 done, the ERP and two warehouse systems in colocation until the ERP is retired, the store kit in every store, and the building handed over in month 30 [4] [15].

<a id="fig-anchors"></a>

![Swimlane with three lanes: network, data centre and stores. In the network lane, the acquired stores move to the new WAN in 2026, all stores by the end of 2027, and the hubs leave the data centre by month 24. In the data centre lane, hall C shuts in month 14, hall B in month 24, and hall A is handed over in month 30 after wave 4. In the stores lane, the kit pilot in 12 stores in 2026 leads to the rollout to all stores by mid-2028. The new WAN is needed before wave 3 moves store-facing services and before the hubs leave the data centre.](draft_files/diagram-1.svg)

Figure 1. Swimlane diagram: Three anchors and the programmes that hang on them

<a id="sec-work_packages"></a>

# Work Packages

The gaps are grouped into 16 work packages. The tables below come from `data/work_packages.csv`: the packages in start order, then the quarters in which each runs.

<a id="tbl-roadmap-packages"></a>**Table 4.** Work packages, in start order

| Work package | Plateau | Start | End | Depends on | Owner |
| :--- | :--- | :---: | :---: | :--- | :--- |
| WP-01 — Provider selection and a three-year commitment | T1 Foundations and first exits | 2025 Q3 | 2025 Q4 | — | Head of cloud platform |
| WP-02 — Placement of the 150 applications and the placement policy | T1 Foundations and first exits | 2025 Q4 | 2026 Q1 | — | Chief architect |
| WP-04 — Hall C: test and development systems to the cloud; hall shut | T1 Foundations and first exits | 2026 Q1 | 2027 Q1 | WP-02 | Head of infrastructure |
| WP-06 — Landing zone rebuilt in code as a product | T1 Foundations and first exits | 2026 Q1 | 2026 Q4 | — | Cloud foundation lead |
| WP-07 — Store kit pilot in 12 stores | T1 Foundations and first exits | 2026 Q1 | 2026 Q4 | WP-02 | Store technology lead |
| WP-10 — SaaS replacements track | T2 Network and core moved | 2026 Q1 | 2027 Q4 | WP-02 | Migration programme lead |
| WP-12 — Network hubs in two colocation metros; interconnects to the primary cloud | T2 Network and core moved | 2026 Q1 | 2027 Q4 | — | Network lead |
| WP-03 — Colocation estate to one hyperconverged cluster on another hypervisor | T1 Foundations and first exits | 2026 Q2 | 2026 Q3 | — | Head of infrastructure |
| WP-05 — Migration wave 2: test and development and internal applications | T1 Foundations and first exits | 2026 Q2 | 2026 Q4 | WP-02 | Migration programme lead |
| WP-08 — Acquired stores onto the new store WAN | T1 Foundations and first exits | 2026 Q2 | 2026 Q4 | — | Network lead |
| WP-09 — Migration wave 3: customer-facing services and data platform | T2 Network and core moved | 2026 Q3 | 2027 Q2 | WP-02 | Migration programme lead |
| WP-13 — Exit plans and a yearly restore test for important services | T2 Network and core moved | 2026 Q3 | 2027 Q4 | WP-01 | Head of cloud platform |
| WP-11 — All stores on the new store WAN before the old contract ends | T2 Network and core moved | 2027 Q1 | 2027 Q4 | WP-08 | Network lead |
| WP-15 — Store kit rollout to all stores | T3 No owned data centre | 2027 Q1 | 2028 Q2 | WP-07 | Store technology lead |
| WP-14 — Migration wave 4: store back ends and shared services; ERP to colocation | T3 No owned data centre | 2027 Q2 | 2028 Q1 | WP-09 | Migration programme lead |
| WP-16 — Hall A: shared services and network hub out; building handed over | T3 No owned data centre | 2027 Q2 | 2028 Q2 | WP-09 | Head of infrastructure |

<a id="tbl-roadmap-timeline"></a>**Table 5.** Transition timeline

| ID | 2025 Q3 | 2025 Q4 | 2026 Q1 | 2026 Q2 | 2026 Q3 | 2026 Q4 | 2027 Q1 | 2027 Q2 | 2027 Q3 | 2027 Q4 | 2028 Q1 | 2028 Q2 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| WP-01 | ■ | ■ |  |  |  |  |  |  |  |  |  |  |
| WP-02 |  | ■ | ■ |  |  |  |  |  |  |  |  |  |
| WP-04 |  |  | ■ | ■ | ■ | ■ | ■ |  |  |  |  |  |
| WP-06 |  |  | ■ | ■ | ■ | ■ |  |  |  |  |  |  |
| WP-07 |  |  | ■ | ■ | ■ | ■ |  |  |  |  |  |  |
| WP-10 |  |  | ■ | ■ | ■ | ■ | ■ | ■ | ■ | ■ |  |  |
| WP-12 |  |  | ■ | ■ | ■ | ■ | ■ | ■ | ■ | ■ |  |  |
| WP-03 |  |  |  | ■ | ■ |  |  |  |  |  |  |  |
| WP-05 |  |  |  | ■ | ■ | ■ |  |  |  |  |  |  |
| WP-08 |  |  |  | ■ | ■ | ■ |  |  |  |  |  |  |
| WP-09 |  |  |  |  | ■ | ■ | ■ | ■ |  |  |  |  |
| WP-13 |  |  |  |  | ■ | ■ | ■ | ■ | ■ | ■ |  |  |
| WP-11 |  |  |  |  |  |  | ■ | ■ | ■ | ■ |  |  |
| WP-15 |  |  |  |  |  |  | ■ | ■ | ■ | ■ | ■ | ■ |
| WP-14 |  |  |  |  |  |  |  | ■ | ■ | ■ | ■ |  |
| WP-16 |  |  |  |  |  |  |  | ■ | ■ | ■ | ■ | ■ |

The owners and quarters are illustrative; the months of the data centre phases and waves follow the handbook [5] [4] [15].

<a id="sec-critical-path"></a>

## Critical path

The critical path runs through the network, not through the servers. Wave 3 moves store-facing services whose traffic must come from stores over the new WAN; the hubs cannot leave the data centre before every store has left the old circuits; and hall A cannot be handed over before the hubs and wave 4 are out [15] [17]. The ERP move to colocation is designed in month 3, although it moves in wave 4 [15].

<a id="sec-temporary_architecture"></a>

# Temporary Architecture

<a id="tbl-temporary"></a>**Table 6.** Temporary architecture

| Temporary element | Why | Removed |
| :--- | :--- | :--- |
| Single 1 Gbit/s interconnect from the data centre | Migrated services still reach the ERP in the data centre | When the colocation hubs take over, by month 24 [11] |
| Internet tunnels to the second cloud | Online analytics stays with the second provider until 2027 | When the analytics platform moves [11] |
| One-year virtualization renewal for the data centre hosts | Data centre workloads leave through the waves | At the end of the renewal [14] |
| Two rented cooling units in hall A | The cooling refresh due in 2027 is cancelled | With the handover [4] |

<a id="sec-dependencies_and_risks"></a>

# Dependencies and Risks

- **The network gates the waves.** A late store WAN would delay wave 3 and leave committed cloud spend unused [17].
- **The commitment assumes the waves.** The commitment is sized to a confident minimum, with a clause to move unused amounts to the next year once [18].
- **Shared services hide in the halls.** The exit plan counts 34 network and shared services; the store WAN hub and the backup system for stores are the hardest to move [19].
- **People.** Five data centre engineers carry knowledge the exit needs until the last month [20].

**Update of March 2027.** The store WAN rollout runs five months late. Moving wave 3's store-facing services without it would have sent store traffic through the data centre's internet links, which lacked capacity. The programme split wave 3: services used by stores already on the new WAN moved first, and the rest wait five months. Sixty stores are brought forward to the new WAN, within the reductions the old contract allows, because wave 3 needs them [15] [17]. The first commitment year, to January 2027, closed about EUR 0.9 million below its minimum, and the carry-over clause moved the gap to the second year [18]. The data centre dates did not move: hall C closed in month 14, February 2027, as planned [15] [5].

<a id="sec-governance"></a>

# Governance

The infrastructure design authority updates the roadmap each quarter; the CIO approves changes to the plateaus; the whole strategy, with this appendix, is reviewed every January before the budget cycle [1] [21]. The scorecard of the strategy's six objectives, reported each quarter and to the board each year from 2026, measures whether the roadmap delivers [2].

<a id="sec-references"></a>

# Related Documents

- Infrastructure principles, version 1.1 (this case).
- Decision record 0001, systems that serve a site's operation (this case).
- The placement records in the inventory.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.4: The Strategy Document and Its Horizon*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.6: Worked Example — Writing the Retailer's Infrastructure Strategy on Four Pages*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.2: From Business Strategy to Infrastructure Strategy*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 6.6: Worked Example — Closing the Primary Data Centre*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch06-data-centre-strategy.qmd
5. DocForge enterprise cloud strategy examples (2026). *An infrastructure strategy on four pages and a place for 150 applications: illustrative assumptions (cases/infrastructure-strategy/assumptions.yaml)*.
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 10.5: Network Roadmaps*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch10-enterprise-network-strategy.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 5.2: Public, Private, Hybrid and Edge*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch05-workload-placement-strategy.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 2.1: Inventory of Sites, Hosts and Services*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch02-knowing-the-infrastructure-estate.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 9.1: Dispositions: the Seven Rs*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch09-migration-and-modernization-portfolio.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 11.6: Worked Example — Replacing the Store MPLS Network*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch11-wide-area-networking.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 12.6: Worked Example — One Network Hub for Two Clouds and a Data Centre*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch12-connecting-sites-and-clouds.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 16.6: Worked Example — A Landing Zone for 42 Accounts Becomes One for 120*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch16-landing-zones-identity-and-guardrails.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 5.6: Worked Example — Placing 150 Applications*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch05-workload-placement-strategy.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 7.6: Worked Example — Leaving a Virtualization Contract*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch07-private-and-hybrid-cloud.qmd
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 9.6: Worked Example — Planning Waves Two to Four*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch09-migration-and-modernization-portfolio.qmd
16. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 3.3: Primary Provider, Multi-Provider and Best of Breed*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch03-sourcing-models-and-provider-selection.qmd
17. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 10.6: Worked Example — A Network Strategy for Nine Countries*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch10-enterprise-network-strategy.qmd
18. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 4.6: Worked Example — A Three-Year Commitment without Lock-In*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch04-business-cases-contracts-and-licensing.qmd
19. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 6.3: Consolidation and Exit Programmes*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch06-data-centre-strategy.qmd
20. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 6.5: Running the Last Years of a Data Centre*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch06-data-centre-strategy.qmd
21. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.5: Roles: Who Owns the Strategy*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
