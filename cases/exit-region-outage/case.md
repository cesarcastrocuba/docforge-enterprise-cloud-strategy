---
title: An exit plan the auditors accepted, and a region outage on a Saturday
summary: The retailer writes exit plans for the 19 important-service applications on its primary provider, finds that its first restore elsewhere takes 31 hours and its first rebuild trips on a secrets service, and a year later loses part of its primary region on the busiest Saturday before the holidays; online ordering recovers within tolerance, while stores sell offline beyond their two-hour design.
source:
  title: Enterprise Cloud Strategy Handbook
  url: https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
  section: "18.5, 18.6, 19.2, 19.5, 19.6"
---
# An exit plan the auditors accepted, and a region outage on a Saturday

This is the brief the head of cloud platform and the resilience team work from. Facts marked
*(handbook 18.6)* or similar come from the section of the *Enterprise Cloud Strategy Handbook* named in
brackets; figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs 220 stores, 4 warehouses and an online shop in nine countries. Its six
important business services have impact tolerances from 2 hours (store sales) to 72 hours (supplier payment). Its 23 important-service
applications are tier 1, and identity, the transit hubs, DNS and key management are tier 0
*(handbook 19.1)*. After the data centre exit, 19 of the 23 depend on the primary provider, and the
identity service and two SaaS suppliers run in the same provider region *(handbook 18.1)*.

The board accepted that concentration with exit plans as a condition *(handbook 18.6)*. The retailer
is an important entity under NIS2; it is not a financial entity, but its auditors use DORA practices
as a reference for exit strategies *(handbook 17.2)*.

## 2. Business context and drivers

- **The auditors' question.** In 2027 the auditors asked how the retailer would continue if its
  primary provider failed or had to be left; guidance from its NIS2 supervisor asked the same
  *(handbook 18.6; year assumed)*.
- **Tolerances.** Online ordering must recover within 4 hours, store sales within 2; stores sell
  offline for 2 hours *(handbook 19.2, 19.6)*.
- **Tests that missed.** The first restore of order data in an alternative environment took 31
  hours against 24; the first regional failover of the order platform took 5 hours 40 minutes against
  4 *(handbook 18.5, 19.5)*.

## 3. Current state

| Area | Start of 2027 |
| --- | --- |
| Register | 63 infrastructure contracts, 7 tier 1: two clouds, two colocation operators, the WAN provider, the security service edge provider and the identity service *(handbook 18.2)* |
| Regions | Tier 1 services in three zones of the primary region; recovery to a second EU region within 4 hours *(handbook 19.2)* |
| Portability | Order, stock and payment-related services on Kubernetes, an open-source relational engine and open table formats; other services use managed services freely *(handbook 18.3, 18.4)* |
| Recovery vault | A separate cloud organization; important services recovered in about 22 hours against 24 *(handbook 19.3)* |
| Stores | Offline procedures on a printed card and on handhelds; offline card limits set per country *(handbook 19.4, 11.6)* |

## 4. The problem

*How does the retailer show that it could leave its primary provider, or survive the loss of its
primary region, when the tests say it cannot yet?* The trap is a plan that is complete on paper: a
secrets service treated as configuration, and a store offline limit shorter than the regional
recovery time.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Exit plans | Important-service applications with a plan and an owner | 19 of 19 *(handbook 18.6)* |
| Stressed exit | Order, stock and payment running elsewhere | 4 weeks *(handbook 18.6)* |
| Data elsewhere | Order data restored at the European provider | Within 24 hours *(handbook 18.5)* |
| Regional recovery | Tier 1 services in the second region | Within 4 hours *(handbook 19.2)* |
| Tolerances | Important business services within tolerance during an outage | All *(handbook 19.6)* |

## 6. Scope

**In scope:** exit strategy and plans for the primary provider, the European provider as target, data
exports and restore tests, regional failover, the response to the outage of November 2028 and the
resilience scenarios after it.

**Out of scope:** the recovery vault's design (the security cases), the landing zone (the landing zone
case), the stores' network (the store network case).

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of cloud platform | Exit strategy and regional recovery | Owns them (A) |
| Exit plan owners | One plan per important service | Write and test it (R) |
| Incident commander | Decisions during a major incident | Declares failover (A) |
| Payment team | Offline card limits | Sets and raises them (R) |
| Head of store operations | Stores that keep selling | Consulted on the offline design (C) |
| Auditors | Evidence of exit and recovery | Accept or recommend (C) |
| Board | Concentration and resilience | Receives the yearly report, funds changes (A) |

## 8. Requirements

1. A plan for exit and regional recovery, with tiers, objectives and tests.
2. Learn from the region outage of November 2028.
3. Resilience scenarios that turn the lessons into measurable targets.

## 9. Constraints

- The European provider holds a minimal standing environment and storage, not a copy of the estate
  *(handbook 18.6)*.
- Daily exports in open formats use separate credentials from the primary provider *(handbook 18.6)*.
- The 2-hour tolerance for store sales stays *(handbook 19.6)*.

## 10. Assumptions and open questions

The calendar, the dates and times of the tests, the clock times of the outage and the fitness
checks are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **continuity plan** for exit and regional recovery.
2. A **postmortem** of the Saturday region outage.
3. **Quality scenarios** for resilience after it.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Continuity plan | Requirement 1 |
| Postmortem | Requirement 2 |
| Quality scenarios | Requirement 3 |

## Trade-offs accepted

- A standing environment at the European provider is minimal: a stressed exit takes four weeks, not
  hours *(handbook 18.6)*.
- Offline card limits raised during an outage accept some fraud risk *(handbook 19.6)*.
- A failover decision after 30 minutes without a provider estimate will sometimes fail over for an
  outage that would have ended soon *(handbook 19.6)*.

## What happened

- **Secrets are a dependency.** The first rebuild of the order platform at the European provider
  failed on its first day: it read secrets from the primary provider's secrets service. A portable
  secrets store took the second attempt to smoke tests in four days *(handbook 18.6)*.
- **Measured times.** 22 hours for the order data restore and four days for the rebuild; the auditors
  accepted the exit position and asked for a test of payment reconciliation the next year *(handbook
  18.6)*.
- **The Saturday.** On 25 November 2028 the primary region partly failed for about seven hours.
  Online ordering recovered in 2 hours 50 minutes; stores ran offline for 3 hours 20 minutes, beyond
  their 2-hour design, and lost about 3 % of the day's store revenue *(handbook 19.6; date assumed)*.
- **What changed.** The store offline design went to 4 hours and the failover trigger to 30 minutes
  without a provider estimate *(handbook 19.6)*.

## Provenance

The facts come from Sections 11.6, 17.2, 18.1 to 18.6 and 19.1 to 19.6 of the *Enterprise Cloud
Strategy Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html)
- *Security architecture cases*: [Cyber recovery vault for important business services](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cyber-recovery-vault/index.html)
- *Data architecture cases*: [Four stores and two regions for the order platform](https://cesarcastrocuba.github.io/docforge-data-architecture/site/order-platform-stores/index.html)
- *Cloud and network architecture cases*: [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html)
- *Cloud and network architecture cases*: [Finding the single zone in a multi-zone design, and rebuilding the order platform from the vault](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/zone-and-region-recovery/index.html)
- *Cloud and network architecture cases*: [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html)
- *Infrastructure engineering cases*: [A GitOps agent in every cluster, a test environment rebuilt in two hours, and a cluster restored into the other region](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/rebuild-and-restore/index.html)
