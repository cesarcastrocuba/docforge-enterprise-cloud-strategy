---
title: "Migration Plan: Waves Two to Four and the Three Halls"
subtitle: "Empty the owned data centre hall by hall by month 30, one difficult group per wave"
doc_type: "migration-plan"
program: "Data centre exit 2026-2028"
version: "1.2.0"
status: "Approved"
owner: "Migration programme lead"
start: "2026-04-01"
end: "2028-06-30"
language: "en"
date: "2028-07-14"
diagram_style: classic
data:
  workloads: "data/workloads.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Migration programme lead"
  reviewers:
    - "Head of infrastructure"
    - "Head of cloud platform"
    - "Chief architect"
    - "Store technology lead"
  approvers:
    - "CIO"
  history:
    - version: "1.0.0"
      date: "2026-03-20"
      author: "Migration programme lead"
      changes: "Nineteen dependency groups, waves 2 to 4, SaaS track, hall phases and the ERP move designed in month 3"
    - version: "1.1.0"
      date: "2026-11-27"
      author: "Migration programme lead"
      changes: "Store WAN five months late: wave 3 split into services for stores already on the new WAN and the rest"
    - version: "1.2.0"
      date: "2028-07-14"
      author: "Migration programme lead"
      changes: "Closing version after the handover of month 30: results, the store backup system found in month 26, decommissioning record"
---

# Context and Scope {#sec-context_and_scope}

Quillmere Retail Group confirmed in December 2025 that it would leave its owned primary data centre. Wave 1 had started under an exit plan of February 2025 [@dcx-handbook-6-6] [@dcx-assumptions]. The strategy set the end date at month 30 from the decision, June 2028, so the lease notice of 18 months went out in month 12, December 2026 [@dcx-handbook-6-6] [@dcx-assumptions]. Wave 1, which moved seven applications from April to October 2025, is covered by the enterprise architecture cases [@dcx-handbook-9-1].

This plan covers the rest: waves 2 to 4, a parallel track for SaaS replacements and the exit of the three halls. The placement plan gives each application its target; this plan decides the order and the way [@dcx-handbook-5-6].

<!-- standards -->

# Baseline {#sec-baseline}

| Item | Month 0 |
| :--- | :--- |
| Applications | About 150; 7 moved in wave 1 [@dcx-handbook-9-6] |
| Building | Three halls with separate cooling: hall C test and development, hall B applications, hall A shared services, network hub and the ERP [@dcx-handbook-6-6] |
| Workloads | 980 virtual machines, 210 physical servers and 34 network and shared services [@dcx-handbook-6-3] |
| Dependencies | 214 found only in 60 days of network flows, among them a payment reconciliation job that read a file share every night [@dcx-handbook-2-3] |
| Decommissioning | 31 of wave 1's 64 servers switched off; two owners had not approved decommissioning [@dcx-handbook-9-5] |

: Baseline [@dcx-handbook-6-6] {#tbl-baseline}

# Target {#sec-target}

Of the 150 applications, 8 retire, 27 become SaaS, 7 run at the edge, 3 move to colocation and the rest run in the primary public cloud [@dcx-handbook-9-6]. This plan holds 136 of them: 123 in waves 2 to 4 and 13 in the SaaS track. The 7 edge applications move to the store kit as it reaches each store, outside the waves; G-13 moves only their central parts. Of the 27 SaaS replacements, 19 are cut over here. The other 8 replace applications of wave 1 or of this plan later, through the ERP retirement programme [@dcx-assumptions]. After month 30 no owned data centre remains; about 12 racks in the existing colocation site hold the ERP and two warehouse systems until the ERP is retired, and the site becomes the first network hub [@dcx-handbook-6-6] [@dcx-handbook-5-6].

# Strategy by Workload {#sec-strategy_by_workload}

The architects formed 19 dependency groups from inventory and flow data. A group moves together, because splitting it would put a chatty dependency across a WAN link [@dcx-handbook-9-6]. The table below comes from `data/workloads.csv`; the groups and their counts are illustrative, the totals per wave follow the handbook [@dcx-assumptions].

<!-- migration-inventory -->

<!-- migration-strategy-summary -->

Every rehosted application gets a modernization review date within 18 months, so that rehosting is a step, not a destination [@dcx-handbook-9-6].

# Waves and Schedule {#sec-waves_and_schedule}

| Wave | Months | Dates | Actual months | Applications | Content |
| :--- | :--- | :--- | :--- | ---: | :--- |
| 2 | 4-10 | April to October 2026 | 4-10 | 31 | Test and development systems, internal applications, first SaaS cut-overs; hall C closes |
| 3 | 9-18 | September 2026 to June 2027 | 9-23; second part after the new WAN | 46 | Customer-facing services, data platform, replenishment and supplier payment group |
| 4 | 16-26 | April 2027 to February 2028 | 16-26 | 46 | Remaining internal systems, store back ends, shared services, ERP to colocation |
| SaaS track | 3-24 | March 2026 to December 2027 | 3-24 | 13 | Replacements not cut over in waves 2 to 4 |

: Waves [@dcx-handbook-9-6] [@dcx-assumptions] {#tbl-waves}

Seven internal tools moved from wave 2 to wave 4, beside the remaining internal systems, so wave 2 holds 31 applications [@dcx-handbook-9-6]. Each wave holds one difficult group, marked high in the inventory: the hall C systems in wave 2, replenishment in wave 3 and the shared services of the building in wave 4. Wave 3 holds the replenishment group, the hardest in dependencies, so that its problems show in the middle of the programme and not at its end [@dcx-handbook-9-6].

<!-- migration-waves -->

In the generated tables the SaaS track appears as wave 5, so that its 13 replacements stay out of the wave totals. It runs in parallel, from month 3 to month 24.

From wave 2 a migration factory ran with four teams: assessment, migration engineering, testing and cut-over. A partner provided half the engineering capacity, funded in part by the provider's migration credits [@dcx-handbook-9-4].

# Dependencies {#sec-dependencies}

The halls follow the waves:

| Phase | Months | Content |
| :--- | :--- | :--- |
| Decide and notify | 0-12 | Placement of all workloads; lease notice in month 12 |
| Hall C | 3-14 | Test and development systems to cloud; hall shut in month 14 |
| Hall B | 10-24 | Applications in waves two and three; hall shut in month 24 |
| Hall A | 18-30 | Shared services, network hub and last systems; ERP to colocation |
| Handover | 30 | Building returned; contracts ended |

: Hall phases [@dcx-handbook-6-6] {#tbl-halls}

```diagram
type: dataflow
id: fig-halls
title: "Where the contents of the three halls went"
orientation: portrait
alt: "Hall C's test and development systems go to non-production cloud accounts. Hall B's applications go to production cloud accounts in waves 2 and 3. Hall A's shared services are rebuilt as cloud services, its network hub moves to the colocation hubs, and the ERP with two warehouse systems moves to about 12 racks in colocation."
elements:
  - {id: hc, kind: store, label: "D1 Hall C", at: [0, 0]}
  - {id: hb, kind: store, label: "D2 Hall B", at: [0, 1]}
  - {id: ha, kind: store, label: "D3 Hall A", at: [0, 2]}
  - {id: mig, kind: process, label: "1. Waves 2 to 4", at: [1, 1]}
  - {id: np, kind: external, label: "Non-production accounts", at: [2, 0]}
  - {id: prod, kind: external, label: "Production accounts", at: [2, 1]}
  - {id: colo, kind: external, label: "Colocation, 12 racks", at: [2, 2]}
  - {id: hubs, kind: external, label: "Colocation network hubs", at: [2, 3]}
relations:
  - {from: hc, to: mig, label: "Test and development"}
  - {from: hb, to: mig, label: "Applications"}
  - {from: ha, to: mig, label: "Shared services, network hub, ERP"}
  - {from: mig, to: np, label: "Month 14"}
  - {from: mig, to: prod, label: "Months 4 to 26; shared services rebuilt"}
  - {from: mig, to: colo, label: "ERP and two warehouse systems"}
  - {from: mig, to: hubs, label: "Network hub"}
```

Two dependencies outside the building shaped the plan. Wave 3 moves store-facing services whose traffic must come from stores over the new WAN; the data centre's internet links lack the capacity to carry it [@dcx-handbook-9-6]. And the ERP move to colocation was designed in month 3, although it moved in wave 4, because the systems that left in waves 2 and 3 needed new APIs to reach it [@dcx-handbook-9-6] [@dcx-handbook-9-3].

# Data Migration {#sec-data_migration}

Databases moved with their group. The two largest clusters followed the licence decision of the commitment: the merchandising cluster to dedicated hosts with its licences, the customer cluster to a managed open-source database [@dcx-handbook-4-4] [@dcx-assumptions]. Data of retired applications was archived read-only with an owner and a retention date before the servers were switched off [@dcx-assumptions].

# Cutover {#sec-cutover}

Cut-overs ran on weekend nights outside peak trading, with the application owner's go decision two hours before [@dcx-assumptions]. From wave 2 every batch chain was tested end to end before cut-over, after replenishment overran its window by three hours in wave 1 on an ERP interface left in the data centre [@dcx-handbook-9-2].

# Rollback {#sec-rollback}

Each cut-over kept the source servers powered off but intact for two weeks, with a tested way back. Rollback was used twice in waves 2 to 4, both times for a missed dependency found in the first business day [@dcx-assumptions].

# Validation and Acceptance {#sec-validation_and_acceptance}

An application is accepted when its owner confirms its business checks, its monitoring and backups run in the target, and its recovery test matches its tier. The migration counts as done only when the source servers are switched off [@dcx-handbook-9-5].

# Decommissioning {#sec-decommissioning}

After wave 1 the dashboard showed seven applications migrated but only 31 of 64 servers switched off [@dcx-handbook-9-5]. The decommissioning rate became the headline measure of waves 2 to 4, reported weekly beside the migration count [@dcx-handbook-9-6].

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

: Decommissioning record [@dcx-handbook-6-3] [@dcx-handbook-6-6] [@dcx-handbook-9-6] {#tbl-decommissioning}

Every storage device that left a hall was purged or destroyed under NIST SP 800-88 Rev. 2, with a certificate for each device [@dcx-handbook-6-3] [@dcx-nist-sp-800-88r2]. The exit closed only when the last maintenance contract and licence had ended [@dcx-handbook-6-6].

## A wave that waited for the network {#sec-v11}

In version 1.1 the store WAN rollout ran five months late. Moving wave 3's store-facing services without it would have sent store traffic through the data centre's internet links, which lacked capacity. The programme split wave 3: services used by stores already on the new WAN moved first, and the rest waited five months [@dcx-handbook-9-6]. The hall dates held, because hall B had slack until month 24. The delay cost elsewhere: the first year of the cloud commitment fell about 0.9 million euros short of its minimum and was carried over [@dcx-handbook-4-6].

## A shared service nobody owned {#sec-v12}

In month 26, February 2028, the team found that the backup system for store servers ran in hall A. It had no owner in the inventory and had been classed as a data centre system, due to be switched off with the hall. Moving it required a new design: store backups went to an immutable vault in the cloud. The work took two months and used the whole buffer [@dcx-handbook-6-6]. The postmortem of this case describes it.

# Risks {#sec-risks}

| Risk | Treatment | Outcome |
| :--- | :--- | :--- |
| A late network delays store-facing services | Wave 3 split by store readiness | Used in version 1.1 |
| Owners delay decommissioning | Decommissioning rate as headline measure; approval within two weeks of acceptance | Held |
| Shared services without owners | Every network and shared service given an owner and a target in month 0 | Failed for the store backup system |
| Knowledge leaves before month 30 | Retention bonuses for five data centre engineers, payable on handover | Held; four took roles afterwards |
| Cooling fails in the last year | Two rented cooling units in hall A | Held |

: Risks [@dcx-handbook-6-5] [@dcx-handbook-6-6] {#tbl-risks}

# Communication {#sec-communication}

The programme published the wave calendar to application owners a quarter ahead, the decommissioning dashboard weekly to the CIO and the design authority, and a store notice for each store-facing cut-over through store operations [@dcx-assumptions]. The closing report recommended inventorying shared services in the first month of any future exit [@dcx-handbook-6-6].
