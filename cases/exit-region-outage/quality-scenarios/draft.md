---
title: "Quality Scenarios: Resilience of the Primary Cloud and the Stores"
subtitle: "Ten scenarios after the Saturday region outage"
doc_type: "quality-scenarios"
system: "Tier 0 and tier 1 services in the primary cloud, and the stores that depend on them"
version: "1.1.0"
status: "Approved"
owner: "Head of cloud platform"
language: "en"
date: "2029-01-26"
diagram_style: classic
data:
  scenarios: "data/scenarios.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of cloud platform"
  reviewers:
    - "Head of store operations"
    - "Head of payments"
    - "Exit plan owners"
  approvers:
    - "CIO"
  history:
    - version: "1.0.0"
      date: "2027-12-10"
      author: "Head of cloud platform"
      changes: "Seven scenarios with the continuity plan: QS-01, QS-03, QS-06 to QS-10; stores offline 2 hours"
    - version: "1.1.0"
      date: "2029-01-26"
      author: "Head of cloud platform"
      changes: "After the region outage of 25 November 2028: QS-02 failover decision at 30 minutes; QS-04 stores offline 4 hours; QS-05 offline card limits agreed in advance; results of the day"
---

# Business Drivers {#sec-business_drivers}

The six important business services have impact tolerances from 2 to 24 hours, and the board keeps them [@xro-handbook-19-1] [@xro-handbook-19-6]. Nineteen of the 23 important-service applications depend on the primary provider [@xro-handbook-18-1]. These scenarios turn the continuity plan and the lessons of the region outage into measurable targets, each with a check that keeps it true.

<!-- standards -->

# Utility Tree {#sec-utility_tree}

Ten scenarios sit under four characteristics. Three are rated high in importance and difficulty: the loss of the primary region, stores without central systems for four hours, and a rebuild at the regional provider.

<!-- utility-tree -->

# Quality Attribute Scenarios {#sec-scenarios}

QS-02, QS-04 and QS-05 came from the outage; QS-04 replaces the 2-hour offline target of version 1.0 [@xro-handbook-19-6].

<!-- scenario-catalog -->

# Results of 25 November 2028 {#sec-results}

| Scenario | Target at the time | Result | Met |
| :--- | :--- | :--- | :--- |
| QS-01 Loss of the primary region | Online ordering within 4 hours | 2 hours 50 minutes | Yes |
| QS-02 Failover decision | Not written | 45 minutes after the first alert | **No scenario** |
| QS-03 Tier 0 first | Within 1 hour of the decision | 25 minutes after the decision | Yes |
| QS-04 Stores without central systems | 2 hours offline | 3 hours 20 minutes; tolerance kept by offline selling | **No** |
| QS-05 Offline card limits | Not written | Raised under pressure for the afternoon | **No scenario** |
| QS-06 Replenishment | 24 hours | About six hours late | Yes |

: Results of 25 November 2028 [@xro-handbook-19-6] [@xro-assumptions] {#tbl-results}

The breach was of a design limit, not of a tolerance: store sales stayed within tolerance because tills kept selling offline [@xro-handbook-19-6].

# Fitness Functions {#sec-fitness_functions}

Four of the ten checks run without a person. Regional failovers, store isolation tests and rebuilds need a decision to start and people in stores or on call.

<!-- fitness-functions -->

The exit times come from the tests of 2027: 22 hours for the order data restore, after a first test of 31 hours, and four days for the rebuild of the order platform [@xro-handbook-18-5] [@xro-handbook-18-6].

# Trade-offs and Sensitivity Points {#sec-tradeoffs}

| Conflict | Rule agreed in advance |
| :--- | :--- |
| Waiting for the provider against failing over | Fail over at 30 minutes without a provider estimate, accepting some failovers that were not needed [@xro-handbook-19-6] |
| Selling offline against fraud | Card limits for long outages agreed per country before they are needed [@xro-handbook-19-6] |
| Offline design against cost | 4 hours of offline selling, funded by the board, instead of a faster regional failover [@xro-handbook-19-6] |
| Portability against managed services | Order, stock and payment portable; other services use managed services freely [@xro-handbook-18-4] |

: Conflicts decided before they arise {#tbl-tradeoffs}

The failover trigger is a **sensitivity point**. Counted from the first alert, a decision at 30 minutes and a 4-hour offline design leave 3 hours 30 minutes for tier 1 and the stores' central systems to come back; in November they took 2 hours 35 minutes from the decision [@xro-handbook-19-6] [@xro-assumptions].

# Review and Ownership {#sec-review}

| Scenarios | Owner | Reviewed |
| :--- | :--- | :--- |
| QS-01, QS-02, QS-03, QS-10 | Head of cloud platform | After each exercise and major incident |
| QS-04 | Head of store operations | Each year, before the peak |
| QS-05 | Head of payments | Each year |
| QS-06 | Supply chain platform lead | Each quarter |
| QS-07, QS-08, QS-09 | Exit plan owners | Each year with the exit tests |

: Owners of the scenarios {#tbl-review}

After each major incident the list of events is read against the scenarios; an incident without a scenario produces one within a month.
