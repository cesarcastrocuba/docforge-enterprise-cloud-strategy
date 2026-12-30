---
title: Closing the primary data centre and leaving a virtualization contract
summary: The retailer empties its owned data centre hall by hall in thirty months, moves 123 applications in waves two to four around a store network that came five months late, leaves a virtualization renewal that rose 2.7 times, and finds in month 26 that the backup system of every store ran in the last hall.
source:
  title: Enterprise Cloud Strategy Handbook
  url: https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch06-data-centre-strategy.qmd
  section: "6.3, 6.6, 7.6, 9.6"
---
# Closing the primary data centre and leaving a virtualization contract

This is the brief the data centre exit programme works from. Facts marked *(handbook 6.6)* or similar
come from the section of the *Enterprise Cloud Strategy Handbook* named in brackets; figures marked
*(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group owns a primary data centre built in 2009, with three halls on separate
cooling, and runs a secondary site in colocation *(handbook 6.1, 6.6)*. The exit plan of February 2025
started wave 1. In December 2025, after wave 1 moved seven applications to the cloud, the board
confirmed leaving the owned building and set month 0 *(handbook 6.6, 9.1; months assumed)*. The
enterprise architecture cases follow wave 1 and the
retirement of the legacy ERP; this case follows the rest of the exit, from month 0 in December 2025
to the handover in month 30, June 2028 *(assumed)*.

The facility hosted 980 virtual machines, 210 physical servers and 34 network and shared services
*(handbook 6.6)*. The infrastructure strategy places about 75% of workloads in public cloud by 2028
and keeps colocation only for systems with a retirement date *(handbook 1.6)*.

## 2. Business context and drivers

- **A lease with notice.** The lease needs 18 months' notice *(handbook 6.6)*.
- **A cooling plant at its end.** The cooling plant needs replacement in 2027, at about EUR 2.4
  million *(handbook 6.1; year assumed)*.
- **Inefficiency.** Power usage effectiveness was 1.9 when first measured in 2025: about 620 kW drawn
  for about 330 kW of IT load *(handbook 6.2, 6.4)*.
- **A renewal that nearly tripled.** The virtualization renewal raised costs about 2.7 times, to about EUR
  1.9 million a year, with a three-year minimum term *(handbook 7.6)*.
- **Hidden costs.** About EUR 2.1 million a year of power and cooling was paid by facilities and
  never shown in technology budgets *(handbook 4.1)*.

## 3. Current state

| Area | December 2025 |
| --- | --- |
| Building | Three halls on separate cooling; redundant components, not concurrently maintainable *(handbook 6.2, 6.6)* |
| Workloads | 980 virtual machines on 46 hosts, 210 physical servers, 34 network and shared services *(handbook 6.6, 7.1)* |
| Colocation | Concurrently maintainable, certified to ISO/IEC 27001; 140 virtual machines *(handbook 6.2, 7.1)* |
| Hypervisors | Three, one from the acquisition *(handbook 7.5)* |
| Applications | 7 of about 150 moved in wave 1; 31 of its 64 servers switched off *(handbook 9.5, 9.6)* |
| Old systems | 118 servers past extended support, 74 of them in the data centre *(handbook 2.4)* |
| People | Five data centre engineers and nine server administrators *(handbook 15.2)* |

## 4. The problem

*How does the retailer empty a building of 1,190 servers and 34 shared services in thirty months,
without stopping a store or an important service, and without paying three more years for a
virtualization platform it is leaving?* The trap is the shared services. Applications have owners
who ask when they move; a backup system or a network hub has nobody to ask.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Building returned | Handover | Month 30, June 2028 *(handbook 6.6)* |
| Halls emptied in order | Hall shut | C in month 14, B in month 24, A by month 30 *(handbook 6.6)* |
| Applications moved | Applications in waves 2 to 4 | 123 by month 26 *(handbook 9.6)* |
| Licences not paid for a shrinking estate | Virtualization licences over three years | Far below the EUR 5.7 million of a renewal *(handbook 7.6)* |
| Facility costs stopped | Yearly facility costs | About EUR 6.8 million less *(handbook 6.6)* |

## 6. Scope

**In scope:** waves 2 to 4 and the SaaS track; the hall-by-hall exit; the virtualization contract;
the shared services of the building.

**Out of scope:** wave 1 and the ERP retirement (enterprise architecture cases); the network hubs
(the store network case); the landing zone (the landing zone case).

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| CIO | Exit on date and cost | Sponsor (A) |
| Head of infrastructure | The building, hypervisors, shared services | Leads the exit (R) |
| Migration programme lead | Waves and factory | Runs the waves (R) |
| Head of cloud platform | Landing zone capacity for each wave | Receives workloads (R) |
| Application owners | Their application's move | Approve cut-over and decommissioning (A per application) |
| Store technology lead | Store systems served from the data centre | Consulted (C) |
| Facilities | Lease, power, cooling | Gives notice; returns the building (R) |
| Data centre engineers | Their jobs after month 30 | Consulted; retention terms (C) |

## 8. Requirements

1. A migration plan for waves 2 to 4 and the halls, with dependencies and decommissioning.
2. A cost comparison of the ways out of the virtualization contract.
3. Learn from the shared service that the inventory did not place.

## 9. Constraints

- No major change in peak trading *(assumed)*.
- Store traffic must not cross the data centre's internet links, which lack capacity *(handbook 9.6)*.
- The ERP and two warehouse systems stay on premises until the ERP is retired *(handbook 5.6)*.

## 10. Assumptions and open questions

The calendar, the dependency groups, the scenario costs beyond the handbook's figures and the
details of the backup discovery are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **migration plan** for waves 2 to 4 and the three halls.
2. A **total cost of ownership** of the virtualization options.
3. A **postmortem** of the store backup system.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Migration plan | Requirement 1 |
| Total cost of ownership | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- A one-year renewal for the data centre hosts at about EUR 1.2 million, instead of three years at
  about 5.7 million, with the risk of tight timing *(handbook 7.6)*. The hosts still needed after
  July 2027 are renewed in short steps until the last server stops in month 29 *(assumed)*.
- The cooling refresh cancelled; two rented cooling units cover hall A in its last year
  *(handbook 6.6)*.
- No private cloud: fewer than 60 workloads stay on premises after 2028 *(handbook 7.2)*.

## What happened

- **A backup tool that could not follow.** The colocation move to a new hypervisor, planned for month
  4, waited three months because the backup tool did not support the new hypervisor's snapshots
  *(handbook 7.6)*.
- **A late network.** The store WAN came five months late, and wave 3 was split *(handbook 9.6)*.
- **Short renewals.** Data centre hosts were renewed in short steps from August 2027 until the last
  server stopped in month 29, May 2028 *(assumed)*.
- **The store backups in hall A.** In month 26, February 2028, the team found that the backup system
  for store servers ran in hall A, without an owner in the inventory. Store backups moved to an
  immutable vault in the cloud in two months, using the whole buffer *(handbook 6.6)*. About 60 of
  the 220 stores still ran old store servers, backed up by that system *(assumed)*.
- **Handed over.** The building was returned in month 30. About EUR 6.8 million a year of facility
  costs stopped, against about 0.9 million more for colocation *(handbook 6.6)*.

## Provenance

The facts come from Sections 1.6, 2.4, 4.1, 5.6, 6.1 to 6.6, 7.1 to 7.6, 9.1 to 9.6 and 15.2 of the
*Enterprise Cloud Strategy Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)
- *Security architecture cases*: [Security guardrails for the second cloud migration wave](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cloud-wave-guardrails/index.html)
- *Data architecture cases*: [One lakehouse instead of three platforms](https://cesarcastrocuba.github.io/docforge-data-architecture/site/one-lakehouse/index.html)
- *Cloud and network architecture cases*: [Six clusters for 180 services, five compute platforms, and a report that evicted checkout](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/shared-clusters/index.html)
- *Infrastructure engineering cases*: [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/infrastructure-as-code/index.html)
- *Infrastructure engineering cases*: [Ten images instead of fifty-eight, SSH keys replaced by sessions, and servers that booted without a name](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/images-and-access/index.html)
