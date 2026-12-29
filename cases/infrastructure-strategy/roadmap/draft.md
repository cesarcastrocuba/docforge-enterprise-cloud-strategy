---
title: "Infrastructure Roadmap 2026-2028"
subtitle: "The roadmap appendix of the infrastructure strategy: from one owned data centre to none"
doc_type: "roadmap"
baseline: "An owned primary data centre and a colocation site, about 35% of workloads in one public cloud, a second provider for online analytics, 220 stores on private circuits through the data centre, 31 hand-built cloud accounts growing to 42"
target: "No owned data centre; about 75% of workloads in the primary public cloud; about 12 racks in colocation for systems with a retirement date; every store on the standard kit and the new WAN; network hubs in two colocation metros"
horizon: "2025-Q3 to 2028-Q2"
language: "en"
date: "2027-03-30"
diagram_style: "classic"
data:
  work_packages: "data/work_packages.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Head of cloud platform"
    - "Head of infrastructure"
    - "Network lead"
    - "Migration programme lead"
  approvers:
    - "CIO"
  history:
    - version: "1.0.0"
      date: "2026-01-29"
      author: "Chief architect"
      changes: "Approved by the board with the infrastructure strategy as its third appendix"
    - version: "1.1.0"
      date: "2027-03-30"
      author: "Chief architect"
      changes: "Quarterly update: the store WAN rollout five months late; wave 3 split into stores already on the new WAN and the rest; 60 stores brought forward; the first year of the commitment carried over"
---

# Context and Drivers {#sec-context_and_drivers}

This roadmap is the third appendix of Quillmere Retail Group's infrastructure strategy, beside the inventory summary and the standards catalogue. The strategy itself fits on four pages and one target diagram; the roadmap turns its five core decisions into programmes with dates and owners [@is-handbook-1-4] [@is-handbook-1-6].

The drivers are the business goals and three contract dates. The business wants online sales doubled, delivery reliability and stock availability, and IT cost per order cut by a fifth. NIS2 adds business continuity and disaster recovery; the board set an impact tolerance for each important business service [@is-handbook-1-2]. The dates are harder: the cloud commitment renews in 2026, the store circuits contract ends at the end of 2027, and the data centre handover is due in June 2028, month 30 after the exit decision of December 2025 [@is-handbook-1-6] [@is-handbook-6-6] [@is-assumptions].

The roadmap has three anchors, as the network roadmap does: the end of the store WAN contract, the data centre exit in month 30 and the store kit rollout [@is-handbook-10-5].

<!-- standards -->

# Baseline Architecture {#sec-baseline_architecture}

| Area | Baseline, end of 2025 |
| :--- | :--- |
| Places | Owned primary data centre with three halls; colocation secondary site; primary cloud in two EU regions; second cloud for online analytics; 220 store back offices; about 40 SaaS suppliers [@is-handbook-5-2] |
| Instances | About 1,900: 980 virtual machines and 210 physical servers in the data centre, 450 cloud instances, 260 store servers [@is-handbook-2-1] |
| Workloads in public cloud | About 48% after wave 1, up from 35% [@is-handbook-9-1] |
| Network | All hub roles in the data centre; stores on 20 Mbit/s private circuits without backup; one 1 Gbit/s interconnect to the primary cloud [@is-handbook-11-6] [@is-handbook-12-6] |
| Cloud accounts | 42 at the end of wave 1, including the 31 hand-built ones; new accounts in two to three weeks [@is-handbook-16-6] |
| Spend | About EUR 41 million a year without staff [@is-handbook-1-6] |

: Baseline {#tbl-baseline}

# Target Architecture {#sec-target_architecture}

The target for 2028 has about 75% of workloads in public cloud and no owned data centre. Colocation holds only systems with a retirement date. All stores run the standard kit, and recovery is tested for all 23 important-service applications [@is-handbook-1-6].

| Application group | Applications | Target place |
| :--- | ---: | :--- |
| Customer-facing digital services | 41 | Public cloud, two EU regions |
| Core business systems | 23 | 9 SaaS, 11 public cloud, 3 colocation until the ERP is retired |
| Data and analytics | 19 | Public cloud next to the data platform |
| Store and warehouse systems | 12 | 7 at the edge, 5 in the cloud |
| Internal and supporting | 55 | 18 SaaS, 29 public cloud, 8 retired |

: Target place per application group [@is-handbook-5-6] {#tbl-target}

The colocation need after the exit is about 12 racks, in the existing colocation site, which also becomes the first network hub [@is-handbook-5-6] [@is-handbook-6-6].

# Gap Analysis {#sec-gap_analysis}

| Gap | From | To | Closed by |
| :--- | :--- | :--- | :--- |
| Workloads in the owned data centre | 980 virtual machines, 210 physical servers, 34 network and shared services | None | WP-04, WP-05, WP-09, WP-14, WP-16 |
| Store network | Private circuits through the data centre | Internet transport with cellular backup and local breakout | WP-08, WP-11 |
| Network hub | In the data centre | Two colocation metros, interconnects to two provider locations | WP-12 |
| Store servers | 260 servers of seven models | One standard kit with central updates | WP-07, WP-15 |
| Accounts | Built by hand | Vended from code | WP-06 |
| Exit | No tested exit for important services | Exit plans and a yearly restore test | WP-13 |
| Hypervisors | Three, one from the acquisition | One on premises | WP-03 |

: Gaps between baseline and target [@is-handbook-1-6] {#tbl-gaps}

# Transition Plateaus {#sec-transition_plateaus}

## T1 Foundations and first exits {#sec-plateau-t1}

By the end of 2026: the new commitment signed, every application placed, the colocation estate on one hypervisor, hall C emptied, wave 2 done, the landing zone rebuilt in code, the store kit proved in 12 stores and the 40 acquired stores on the new WAN [@is-handbook-7-6] [@is-handbook-9-6] [@is-handbook-11-6]. The lease notice goes out in month 12, December 2026 [@is-handbook-6-6].

## T2 Network and core moved {#sec-plateau-t2}

By the end of 2027: wave 3 done, every store on the new WAN before the old contract ends, the hubs in two colocation metros and hall B shut in month 24 [@is-handbook-6-6] [@is-handbook-12-6]. The second provider's analytics platform joins the primary provider in 2027 [@is-handbook-3-3].

## T3 No owned data centre {#sec-plateau-t3}

By June 2028: wave 4 done, the ERP and two warehouse systems in colocation until the ERP is retired, the store kit in every store, and the building handed over in month 30 [@is-handbook-6-6] [@is-handbook-9-6].

```diagram
type: swimlane
orientation: landscape
id: fig-anchors
title: "Three anchors and the programmes that hang on them"
alt: "Swimlane with three lanes: network, data centre and stores. In the network lane, the acquired stores move to the new WAN in 2026, all stores by the end of 2027, and the hubs leave the data centre by month 24. In the data centre lane, hall C shuts in month 14, hall B in month 24, and hall A is handed over in month 30 after wave 4. In the stores lane, the kit pilot in 12 stores in 2026 leads to the rollout to all stores by mid-2028. The new WAN is needed before wave 3 moves store-facing services and before the hubs leave the data centre."
lanes:
  - {id: net, label: Network}
  - {id: dc, label: Data centre}
  - {id: st, label: Stores}
steps:
  - {id: acq, lane: net, kind: task, label: "Acquired stores on new WAN, 2026", at: 0}
  - {id: all, lane: net, kind: task, label: "All stores on new WAN, end 2027", at: 2}
  - {id: hubs, lane: net, kind: task, label: "Hubs out of data centre, month 24", at: 3}
  - {id: hc, lane: dc, kind: task, label: "Hall C shut, month 14", at: 1}
  - {id: w3, lane: dc, kind: task, label: "Wave 3, store-facing services", at: 2}
  - {id: ha, lane: dc, kind: task, label: "Hall A handed over, month 30", at: 4}
  - {id: pilot, lane: st, kind: task, label: "Kit pilot, 12 stores, 2026", at: 0}
  - {id: roll, lane: st, kind: task, label: "Kit in every store, mid-2028", at: 4}
flows:
  - {from: acq, to: all}
  - {from: all, to: w3, label: "needs new WAN"}
  - {from: all, to: hubs}
  - {from: hc, to: w3}
  - {from: hubs, to: ha}
  - {from: w3, to: ha}
  - {from: pilot, to: roll}
```

# Work Packages {#sec-work_packages}

The gaps are grouped into 16 work packages. The tables below come from `data/work_packages.csv`: the packages in start order, then the quarters in which each runs.

<!-- roadmap-plan -->

The owners and quarters are illustrative; the months of the data centre phases and waves follow the handbook [@is-assumptions] [@is-handbook-6-6] [@is-handbook-9-6].

## Critical path {#sec-critical-path}

The critical path runs through the network, not through the servers. Wave 3 moves store-facing services whose traffic must come from stores over the new WAN; the hubs cannot leave the data centre before every store has left the old circuits; and hall A cannot be handed over before the hubs and wave 4 are out [@is-handbook-9-6] [@is-handbook-10-6]. The ERP move to colocation is designed in month 3, although it moves in wave 4 [@is-handbook-9-6].

# Temporary Architecture {#sec-temporary_architecture}

| Temporary element | Why | Removed |
| :--- | :--- | :--- |
| Single 1 Gbit/s interconnect from the data centre | Migrated services still reach the ERP in the data centre | When the colocation hubs take over, by month 24 [@is-handbook-12-6] |
| Internet tunnels to the second cloud | Online analytics stays with the second provider until 2027 | When the analytics platform moves [@is-handbook-12-6] |
| One-year virtualization renewal for the data centre hosts | Data centre workloads leave through the waves | At the end of the renewal [@is-handbook-7-6] |
| Two rented cooling units in hall A | The cooling refresh due in 2027 is cancelled | With the handover [@is-handbook-6-6] |

: Temporary architecture {#tbl-temporary}

# Dependencies and Risks {#sec-dependencies_and_risks}

- **The network gates the waves.** A late store WAN would delay wave 3 and leave committed cloud spend unused [@is-handbook-10-6].
- **The commitment assumes the waves.** The commitment is sized to a confident minimum, with a clause to move unused amounts to the next year once [@is-handbook-4-6].
- **Shared services hide in the halls.** The exit plan counts 34 network and shared services; the store WAN hub and the backup system for stores are the hardest to move [@is-handbook-6-3].
- **People.** Five data centre engineers carry knowledge the exit needs until the last month [@is-handbook-6-5].

**Update of March 2027.** The store WAN rollout runs five months late. Moving wave 3's store-facing services without it would have sent store traffic through the data centre's internet links, which lacked capacity. The programme split wave 3: services used by stores already on the new WAN moved first, and the rest wait five months. Sixty stores are brought forward to the new WAN, within the reductions the old contract allows, because wave 3 needs them [@is-handbook-9-6] [@is-handbook-10-6]. The first commitment year, to January 2027, closed about EUR 0.9 million below its minimum, and the carry-over clause moved the gap to the second year [@is-handbook-4-6]. The data centre dates did not move: hall C closed in month 14, February 2027, as planned [@is-handbook-9-6] [@is-assumptions].

# Governance {#sec-governance}

The infrastructure design authority updates the roadmap each quarter; the CIO approves changes to the plateaus; the whole strategy, with this appendix, is reviewed every January before the budget cycle [@is-handbook-1-4] [@is-handbook-1-5]. The scorecard of the strategy's six objectives, reported each quarter and to the board each year from 2026, measures whether the roadmap delivers [@is-handbook-1-6].

# Related Documents {#sec-references}

- Infrastructure principles, version 1.1 (this case).
- Decision record 0001, systems that serve a site's operation (this case).
- The placement records in the inventory.
