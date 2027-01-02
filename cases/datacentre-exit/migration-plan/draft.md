# Migration Plan: Waves Two to Four and the Three Halls

*Empty the owned data centre hall by hall by month 30, one difficult group per wave*

2028-07-14
<a id="sec-context_and_scope"></a>

# Context and Scope

Quillmere Retail Group confirmed in December 2025 that it would leave its owned primary data centre. Wave 1 had started under an exit plan of February 2025 [1] [2]. The strategy set the end date at month 30 from the decision, June 2028, so the lease notice of 18 months went out in month 12, December 2026 [1] [2]. Wave 1, which moved seven applications from April to October 2025, is covered by the enterprise architecture cases [3].

This plan covers the rest: waves 2 to 4, a parallel track for SaaS replacements and the exit of the three halls. The placement plan gives each application its target; this plan decides the order and the way [4].

This document follows [AWS 7 Rs migration strategies](https://docs.aws.amazon.com/prescriptive-guidance/latest/large-migration-guide/migration-strategies.html) and [TOGAF Standard, 10th Edition, ADM phase F](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-baseline"></a>

# Baseline

<a id="tbl-baseline"></a>**Table 1.** Baseline [1]

| Item | Month 0 |
| :--- | :--- |
| Applications | About 150; 7 moved in wave 1 [5] |
| Building | Three halls with separate cooling: hall C test and development, hall B applications, hall A shared services, network hub and the ERP [1] |
| Workloads | 980 virtual machines, 210 physical servers and 34 network and shared services [6] |
| Dependencies | 214 found only in 60 days of network flows, among them a payment reconciliation job that read a file share every night [7] |
| Decommissioning | 31 of wave 1's 64 servers switched off; two owners had not approved decommissioning [8] |

<a id="sec-target"></a>

# Target

Of the 150 applications, 8 retire, 27 become SaaS, 7 run at the edge, 3 move to colocation and the rest run in the primary public cloud [5]. This plan holds 136 of them: 123 in waves 2 to 4 and 13 in the SaaS track. The 7 edge applications move to the store kit as it reaches each store, outside the waves; G-13 moves only their central parts. Of the 27 SaaS replacements, 19 are cut over here. The other 8 replace applications of wave 1 or of this plan later, through the ERP retirement programme [2]. After month 30 no owned data centre remains; about 12 racks in the existing colocation site hold the ERP and two warehouse systems until the ERP is retired, and the site becomes the first network hub [1] [4].

<a id="sec-strategy_by_workload"></a>

# Strategy by Workload

The architects formed 19 dependency groups from inventory and flow data. A group moves together, because splitting it would put a chatty dependency across a WAN link [5]. The table below comes from `data/workloads.csv`; the groups and their counts are illustrative, the totals per wave follow the handbook [2].

<a id="tbl-migration-inventory"></a>**Table 2.** Workload inventory

| ID | Workload | Strategy | Wave | Complexity | Owner | Target | Depends on |
| :--- | :--- | :--- | ---: | :--- | :--- | :--- | :--- |
| G-01 | Internal collaboration and marketing tools | Rehost | 2 | Low | Migration programme lead | 5 applications on cloud virtual machines; review for modernization within 18 months | — |
| G-02 | First SaaS cut-overs of support tools | Repurchase | 2 | Low | Owners of HR and finance support tools | 5 applications replaced by SaaS | — |
| G-03 | Applications retired after discovery | Retire | 2 | Low | Application owners | 8 applications switched off and archived | — |
| G-04 | Test and development systems of hall C | Replatform | 2 | High | Head of infrastructure | 7 systems rebuilt from code in non-production accounts; hall C shut in month 14 | — |
| G-05 | Supply chain reporting and planning tools | Replatform | 2 | Medium | Supply chain architect | 6 applications on managed databases | — |
| G-06 | Web shop and mobile app back ends | Replatform | 3 | Medium | Head of digital commerce | 12 applications on managed Kubernetes in two EU regions | — |
| G-07 | Merchandising and pricing | Rehost | 3 | Medium | Commercial domain architect | 2 applications; the merchandising cluster on dedicated hosts with its licences | — |
| G-08 | Customer service and loyalty with the customer cluster | Replatform | 3 | Medium | Customer domain architect | 8 applications; the customer cluster on a managed open-source database | G-06 |
| G-09 | Data platform and analytics | Replatform | 3 | Medium | Lead data architect | 10 applications next to the data platform | — |
| G-10 | Store replenishment and supplier payment | Rehost | 3 | High | Supply chain architect | 7 applications; batch chains tested end to end before cut-over | G-05 |
| G-11 | Store-facing services | Rehost | 3 | Medium | Store technology lead | 7 applications; moved store by store as stores join the new WAN | G-06 |
| G-12 | Remaining internal systems | Rehost | 4 | Low | Migration programme lead | 19 applications, seven of them internal tools moved from wave 2 | G-01 |
| G-13 | Central parts of store systems | Rehost | 4 | Medium | Store technology lead | 6 applications; edge functions on the store kit | G-11 |
| G-14 | Shared services of the building | Replatform | 4 | High | Head of infrastructure | 5 applications and the 34 network and shared services, each to get an owner and a target; the store WAN hub and the store backup system named the hardest; the backup system still without an owner, its target switched off with the hall | — |
| G-15 | Legacy ERP and two warehouse systems | Relocate | 4 | Medium | ERP programme lead | 3 applications to about 12 racks in the existing colocation site until the ERP is retired | G-10 |
| G-16 | Call centre virtual desktops | Repurchase | 4 | Medium | Workplace lead | 1 platform for 600 call centre and contractor users replaced by a cloud desktop service | — |
| G-17 | Payment reconciliation and finance interfaces | Rehost | 4 | Medium | Finance systems lead | 6 applications; the nightly file share read moved to an API | G-15 |
| G-18 | Security and operations tools | Replatform | 4 | Medium | Head of cloud platform | 6 applications on managed services | G-14 |
| G-19 | SaaS track | Repurchase | 5 | Medium | Migration programme lead | 13 replacements cut over between months 3 and 24 outside the waves | G-02 |

<a id="tbl-migration-strategies"></a>**Table 3.** Workloads per migration strategy

| Strategy | Workloads | Share |
| :--- | ---: | ---: |
| Retire | 1 | 5.3% |
| Retain | 0 | 0.0% |
| Rehost | 7 | 36.8% |
| Relocate | 1 | 5.3% |
| Repurchase | 3 | 15.8% |
| Replatform | 7 | 36.8% |
| Refactor | 0 | 0.0% |
| **Total** | **19** | **100.0%** |

Every rehosted application gets a modernization review date within 18 months, so that rehosting is a step, not a destination [5].

<a id="sec-waves_and_schedule"></a>

# Waves and Schedule

<a id="tbl-waves"></a>**Table 4.** Waves [5] [2]

| Wave | Months | Dates | Actual months | Applications | Content |
| :--- | :--- | :--- | :--- | ---: | :--- |
| 2 | 4-10 | April to October 2026 | 4-10 | 31 | Test and development systems, internal applications, first SaaS cut-overs; hall C closes |
| 3 | 9-18 | September 2026 to June 2027 | 9-23; second part after the new WAN | 46 | Customer-facing services, data platform, replenishment and supplier payment group |
| 4 | 16-26 | April 2027 to February 2028 | 16-26 | 46 | Remaining internal systems, store back ends, shared services, ERP to colocation |
| SaaS track | 3-24 | March 2026 to December 2027 | 3-24 | 13 | Replacements not cut over in waves 2 to 4 |

Seven internal tools moved from wave 2 to wave 4, beside the remaining internal systems, so wave 2 holds 31 applications [5]. Each wave holds one difficult group, marked high in the inventory: the hall C systems in wave 2, replenishment in wave 3 and the shared services of the building in wave 4. Wave 3 holds the replenishment group, the hardest in dependencies, so that its problems show in the middle of the programme and not at its end [5].

<a id="tbl-migration-waves"></a>**Table 5.** Migration waves

| Wave | Workloads | Count |
| ---: | :--- | ---: |
| 2 | G-01 — Internal collaboration and marketing tools; G-02 — First SaaS cut-overs of support tools; G-03 — Applications retired after discovery; G-04 — Test and development systems of hall C; G-05 — Supply chain reporting and planning tools | 5 |
| 3 | G-06 — Web shop and mobile app back ends; G-07 — Merchandising and pricing; G-08 — Customer service and loyalty with the customer cluster; G-09 — Data platform and analytics; G-10 — Store replenishment and supplier payment; G-11 — Store-facing services | 6 |
| 4 | G-12 — Remaining internal systems; G-13 — Central parts of store systems; G-14 — Shared services of the building; G-15 — Legacy ERP and two warehouse systems; G-16 — Call centre virtual desktops; G-17 — Payment reconciliation and finance interfaces; G-18 — Security and operations tools | 7 |
| 5 | G-19 — SaaS track | 1 |

In the generated tables the SaaS track appears as wave 5, so that its 13 replacements stay out of the wave totals. It runs in parallel, from month 3 to month 24.

From wave 2 a migration factory ran with four teams: assessment, migration engineering, testing and cut-over. A partner provided half the engineering capacity, funded in part by the provider's migration credits [9].

<a id="sec-dependencies"></a>

# Dependencies

The halls follow the waves:

<a id="tbl-halls"></a>**Table 6.** Hall phases [1]

| Phase | Months | Content |
| :--- | :--- | :--- |
| Decide and notify | 0-12 | Placement of all workloads; lease notice in month 12 |
| Hall C | 3-14 | Test and development systems to cloud; hall shut in month 14 |
| Hall B | 10-24 | Applications in waves two and three; hall shut in month 24 |
| Hall A | 18-30 | Shared services, network hub and last systems; ERP to colocation |
| Handover | 30 | Building returned; contracts ended |

<a id="fig-halls"></a>

![Hall C's test and development systems go to non-production cloud accounts. Hall B's applications go to production cloud accounts in waves 2 and 3. Hall A's shared services are rebuilt as cloud services, its network hub moves to the colocation hubs, and the ERP with two warehouse systems moves to about 12 racks in colocation.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Where the contents of the three halls went

Two dependencies outside the building shaped the plan. Wave 3 moves store-facing services whose traffic must come from stores over the new WAN; the data centre's internet links lack the capacity to carry it [5]. And the ERP move to colocation was designed in month 3, although it moved in wave 4, because the systems that left in waves 2 and 3 needed new APIs to reach it [5] [10].

<a id="sec-data_migration"></a>

# Data Migration

Databases moved with their group. The two largest clusters followed the licence decision of the commitment: the merchandising cluster to dedicated hosts with its licences, the customer cluster to a managed open-source database [11] [2]. Data of retired applications was archived read-only with an owner and a retention date before the servers were switched off [2].

<a id="sec-cutover"></a>

# Cutover

Cut-overs ran on weekend nights outside peak trading, with the application owner's go decision two hours before [2]. From wave 2 every batch chain was tested end to end before cut-over, after replenishment overran its window by three hours in wave 1 on an ERP interface left in the data centre [12].

<a id="sec-rollback"></a>

# Rollback

Each cut-over kept the source servers powered off but intact for two weeks, with a tested way back. Rollback was used twice in waves 2 to 4, both times for a missed dependency found in the first business day [2].

<a id="sec-validation_and_acceptance"></a>

# Validation and Acceptance

An application is accepted when its owner confirms its business checks, its monitoring and backups run in the target, and its recovery test matches its tier. The migration counts as done only when the source servers are switched off [8].

<a id="sec-decommissioning"></a>

# Decommissioning

After wave 1 the dashboard showed seven applications migrated but only 31 of 64 servers switched off [8]. The decommissioning rate became the headline measure of waves 2 to 4, reported weekly beside the migration count [5].

<a id="tbl-decommissioning"></a>**Table 7.** Decommissioning record [6] [1] [5]

| Milestone | Planned | Actual |
| :--- | :--- | :--- |
| Hall C shut | Month 14, February 2027 | Month 14 |
| Hall B shut | Month 24, December 2027 | Month 24 |
| Applications of waves 2 to 4 moved | Month 26 | 123 by month 26 |
| SaaS replacements | Month 24 | 13 by month 24 |
| Last server in hall A switched off | Month 29, May 2028 | Month 29, May 2028 |
| Storage media destroyed by certified methods, certificates filed | Month 29 | Month 29, May 2028 |
| Maintenance contracts and licences ended, inventory and configuration database updated | Month 30 | Month 30, June 2028 |
| Servers and shared services out of the building | 1,190 servers and 34 shared services | All 1,190 switched off after their workloads moved, were rebuilt or retired; the 34 shared services rebuilt in the cloud, moved to the colocation hubs or retired; recorded in the configuration database |
| Building handed over | Month 30 | Month 30, June 2028 |

Every storage device that left a hall was purged or destroyed under NIST SP 800-88 Rev. 2, with a certificate for each device [6] [13]. The exit closed only when the last maintenance contract and licence had ended [1].

<a id="sec-v11"></a>

## A wave that waited for the network

In version 1.1 the store WAN rollout ran five months late. Moving wave 3's store-facing services without it would have sent store traffic through the data centre's internet links, which lacked capacity. The programme split wave 3: services used by stores already on the new WAN moved first, and the rest waited five months [5]. The hall dates held, because hall B had slack until month 24. The delay cost elsewhere: the first year of the cloud commitment fell about 0.9 million euros short of its minimum and was carried over [14].

<a id="sec-v12"></a>

## A shared service nobody owned

In month 26, February 2028, the team found that the backup system for store servers ran in hall A. It had no owner in the inventory and had been classed as a data centre system, due to be switched off with the hall. Moving it required a new design: store backups went to an immutable vault in the cloud. The work took two months and used the whole buffer [1]. The postmortem of this case describes it.

<a id="sec-risks"></a>

# Risks

<a id="tbl-risks"></a>**Table 8.** Risks [15] [1]

| Risk | Treatment | Outcome |
| :--- | :--- | :--- |
| A late network delays store-facing services | Wave 3 split by store readiness | Used in version 1.1 |
| Owners delay decommissioning | Decommissioning rate as headline measure; approval within two weeks of acceptance | Held |
| Shared services without owners | Every network and shared service given an owner and a target in month 0 | Failed for the store backup system |
| Knowledge leaves before month 30 | Retention bonuses for five data centre engineers, payable on handover | Held; four took roles afterwards |
| Cooling fails in the last year | Two rented cooling units in hall A | Held |

<a id="sec-communication"></a>

# Communication

The programme published the wave calendar to application owners a quarter ahead, the decommissioning dashboard weekly to the CIO and the design authority, and a store notice for each store-facing cut-over through store operations [2]. The closing report recommended inventorying shared services in the first month of any future exit [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 6.6: Worked Example — Closing the Primary Data Centre*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch06-data-centre-strategy.qmd
2. DocForge enterprise cloud strategy examples (2026). *Closing the primary data centre and leaving a virtualization contract: illustrative assumptions (cases/datacentre-exit/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 9.1: Dispositions: the Seven Rs*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch09-migration-and-modernization-portfolio.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 5.6: Worked Example — Placing 150 Applications*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch05-workload-placement-strategy.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 9.6: Worked Example — Planning Waves Two to Four*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch09-migration-and-modernization-portfolio.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 6.3: Consolidation and Exit Programmes*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch06-data-centre-strategy.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 2.3: Dependencies and Data Flows*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch02-knowing-the-infrastructure-estate.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 9.5: Measuring Migration Progress*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch09-migration-and-modernization-portfolio.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 9.4: Migration Factories and Partners*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch09-migration-and-modernization-portfolio.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 9.3: Mainframe and Large Legacy Platforms*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch09-migration-and-modernization-portfolio.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 4.4: Software Licensing in the Cloud*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch04-business-cases-contracts-and-licensing.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 9.2: Waves and Sequencing*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch09-migration-and-modernization-portfolio.qmd
13. National Institute of Standards and Technology (2025). *NIST SP 800-88 Rev. 2: Guidelines for Media Sanitization*. https://csrc.nist.gov/pubs/sp/800/88/r2/final
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 4.6: Worked Example — A Three-Year Commitment without Lock-In*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch04-business-cases-contracts-and-licensing.qmd
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 6.5: Running the Last Years of a Data Centre*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch06-data-centre-strategy.qmd
