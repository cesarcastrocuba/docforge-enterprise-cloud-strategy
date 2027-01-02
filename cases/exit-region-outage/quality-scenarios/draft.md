# Quality Scenarios: Resilience of the Primary Cloud and the Stores

*Ten scenarios after the Saturday region outage*

2029-01-26
<a id="sec-business_drivers"></a>

# Business Drivers

The six important business services have impact tolerances from 2 to 72 hours, and the board keeps them [1] [2]. Nineteen of the 23 important-service applications depend on the primary provider [3]. These scenarios turn the continuity plan and the lessons of the region outage into measurable targets, each with a check that keeps it true.

This document follows [ISO/IEC 25010:2023, Product quality model](https://www.iso.org/standard/78176.html), [SEI ATAM utility tree (CMU/SEI-2000-TR-004) and Quality Attribute Workshop (CMU/SEI-2003-TR-016)](https://www.sei.cmu.edu/library/) and Bass, Clements and Kazman, Software Architecture in Practice, 4th edition (2021). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-utility_tree"></a>

# Utility Tree

Ten scenarios sit under four characteristics. Three are rated high in importance and difficulty: the loss of the primary region, stores without central systems for four hours, and a rebuild at the European provider.

<a id="tbl-utility-tree"></a>**Table 1.** Utility tree (importance, difficulty)

| Attribute | Refinement | ID | Scenario | Rating |
| :--- | :--- | :--- | :--- | :--- |
| **Reliability** | Failback | QS-10 | Primary region recovered → Services return without data loss → 0 trading hours used; 0 committed orders lost | (M,M) |
|   | Failover decision | QS-02 | Tier 1 degraded and no provider recovery estimate → Failover of tier 1 is decided → Decision within 30 minutes of the first alert | (H,M) |
|   | Loss of the primary region | QS-01 | Storage and compute fail in the primary region → Tier 1 services run in the second EU region → Online ordering within 4 hours of the first alert | (H,H) |
|   | Replenishment after a failover | QS-06 | Stock positions late after a failover → Orders to suppliers are sent → Within the 24-hour tolerance | (M,L) |
|   | Stores without central systems | QS-04 | Central systems unreachable → Stores keep selling → 4 hours of offline selling with prices and card limits sized for it | (H,H) |
|   | Tier 0 first | QS-03 | Failover starts → Tier 0 confirmed healthy before tier 1 moves → Within 1 hour of the decision | (H,M) |
| **Security** | Offline card limits | QS-05 | Stores offline beyond 2 hours → Limits for long outages apply without a decision under pressure → Pre-agreed limits in force within 15 minutes of the store operations message | (M,M) |
| **Maintainability** | Undeclared dependencies | QS-09 | A provider-specific service is added to a portable application → The change is flagged before release → 100 % of releases of the portable applications checked; 0 unlisted services in production | (M,M) |
| **Flexibility** | Data at the European provider | QS-07 | Stressed exit invoked → Order data restored and readable → Within 24 hours | (H,M) |
|   | Rebuild at the European provider | QS-08 | Stressed exit invoked → Service passes smoke tests → Within 4 weeks; measured 4 days | (H,H) |

<a id="sec-scenarios"></a>

# Quality Attribute Scenarios

QS-02, QS-04 and QS-05 came from the outage; QS-04 replaces the 2-hour offline target of version 1.0 [2].

<a id="tbl-scenario-stimulus"></a>**Table 2.** Scenarios: source, stimulus, artifact and environment

| ID | Source | Stimulus | Artifact | Environment |
| :--- | :--- | :--- | :--- | :--- |
| QS-01 | Provider | Storage and compute fail in the primary region | Tier 1 services | Peak trading day |
| QS-04 | Stores | Central systems unreachable | Tills; handhelds; offline procedures | Trading hours |
| QS-08 | Exit plan owner | Stressed exit invoked | Order platform and its dependencies | European provider |
| QS-02 | Incident commander | Tier 1 degraded and no provider recovery estimate | Major incident procedure | Any hour |
| QS-03 | Platform team | Failover starts | Identity; DNS; transit hubs; key management | Second region |
| QS-07 | Exit plan owner | Stressed exit invoked | Daily exports and restore | European provider |
| QS-05 | Payment team | Stores offline beyond 2 hours | Offline card limits per country | Trading hours |
| QS-09 | Platform team | A provider-specific service is added to a portable application | Deployment pipeline | Any change |
| QS-10 | Platform team | Primary region recovered | Tier 1 services | Planned window |
| QS-06 | Supply chain | Stock positions late after a failover | Replenishment batch | Second region |

<a id="tbl-scenario-response"></a>**Table 3.** Scenarios: response and response measure

| ID | Response | Response measure | Rating |
| :--- | :--- | :--- | :--- |
| QS-01 | Tier 1 services run in the second EU region | Online ordering within 4 hours of the first alert | (H,H) |
| QS-04 | Stores keep selling | 4 hours of offline selling with prices and card limits sized for it | (H,H) |
| QS-08 | Service passes smoke tests | Within 4 weeks; measured 4 days | (H,H) |
| QS-02 | Failover of tier 1 is decided | Decision within 30 minutes of the first alert | (H,M) |
| QS-03 | Tier 0 confirmed healthy before tier 1 moves | Within 1 hour of the decision | (H,M) |
| QS-07 | Order data restored and readable | Within 24 hours | (H,M) |
| QS-05 | Limits for long outages apply without a decision under pressure | Pre-agreed limits in force within 15 minutes of the store operations message | (M,M) |
| QS-09 | The change is flagged before release | 100 % of releases of the portable applications checked; 0 unlisted services in production | (M,M) |
| QS-10 | Services return without data loss | 0 trading hours used; 0 committed orders lost | (M,M) |
| QS-06 | Orders to suppliers are sent | Within the 24-hour tolerance | (M,L) |

<a id="sec-results"></a>

# Results of 25 November 2028

<a id="tbl-results"></a>**Table 4.** Results of 25 November 2028 [2] [4]

| Scenario | Target at the time | Result | Met |
| :--- | :--- | :--- | :--- |
| QS-01 Loss of the primary region | Online ordering within 4 hours | 2 hours 50 minutes | Yes |
| QS-02 Failover decision | Not written | 45 minutes after the first alert | **No scenario** |
| QS-03 Tier 0 first | Within 1 hour of the decision | 25 minutes after the decision | Yes |
| QS-04 Stores without central systems | 2 hours offline | 3 hours 20 minutes; tolerance kept by offline selling | **No** |
| QS-05 Offline card limits | Not written | Raised under pressure for the afternoon | **No scenario** |
| QS-06 Replenishment | 24 hours | About six hours late | Yes |

The breach was of a design limit, not of a tolerance: store sales stayed within tolerance because tills kept selling offline [2].

<a id="sec-fitness_functions"></a>

# Fitness Functions

Four of the ten checks run without a person. Regional failovers, store isolation tests and rebuilds need a decision to start and people in stores or on call.

<a id="tbl-fitness-functions"></a>**Table 5.** Fitness functions

| ID | Fitness function | Automated | Measure it protects |
| :--- | :--- | :--- | :--- |
| QS-01 | Regional failover exercise of tier 1 twice a year | No | Online ordering within 4 hours of the first alert |
| QS-04 | Store isolation test of 4 hours in two stores per country each year | No | 4 hours of offline selling with prices and card limits sized for it |
| QS-08 | One service rebuilt each year; rotating | No | Within 4 weeks; measured 4 days |
| QS-02 | Decision time measured in every exercise and incident | No | Decision within 30 minutes of the first alert |
| QS-03 | Synthetic sign-in; name resolution and key operation from the second region every 5 minutes | Yes | Within 1 hour of the decision |
| QS-07 | Yearly restore of all 19 applications' data; daily check that exports arrived | Yes | Within 24 hours |
| QS-05 | Payment team's yearly review of limits per country | No | Pre-agreed limits in force within 15 minutes of the store operations message |
| QS-09 | Pipeline check of portable applications against the list of allowed services | Yes | 100 % of releases of the portable applications checked; 0 unlisted services in production |
| QS-10 | Failback rehearsed in each regional exercise | No | 0 trading hours used; 0 committed orders lost |
| QS-06 | Late-output alert on the jobs behind replenishment | Yes | Within the 24-hour tolerance |

The exit times come from the tests of 2027: 22 hours for the order data restore, after a first test of 31 hours, and four days for the rebuild of the order platform [5] [6].

<a id="sec-tradeoffs"></a>

# Trade-offs and Sensitivity Points

<a id="tbl-tradeoffs"></a>**Table 6.** Conflicts decided before they arise

| Conflict | Rule agreed in advance |
| :--- | :--- |
| Waiting for the provider against failing over | Fail over at 30 minutes without a provider estimate, accepting some failovers that were not needed [2] |
| Selling offline against fraud | Card limits for long outages agreed per country before they are needed [2] |
| Offline design against cost | 4 hours of offline selling, funded by the board, instead of a faster regional failover [2] |
| Portability against managed services | Order, stock and payment portable; other services use managed services freely [7] |

The failover trigger is a **sensitivity point**. Counted from the first alert, a decision at 30 minutes and a 4-hour offline design leave 3 hours 30 minutes for tier 1 and the stores' central systems to come back; in November they took 2 hours 35 minutes from the decision [2] [4].

<a id="sec-review"></a>

# Review and Ownership

<a id="tbl-review"></a>**Table 7.** Owners of the scenarios

| Scenarios | Owner | Reviewed |
| :--- | :--- | :--- |
| QS-01, QS-02, QS-03, QS-10 | Head of cloud platform | After each exercise and major incident |
| QS-04 | Head of store operations | Each year, before the peak |
| QS-05 | Head of payments | Each year |
| QS-06 | Supply chain platform lead | Each quarter |
| QS-07, QS-08, QS-09 | Exit plan owners | Each year with the exit tests |

After each major incident the list of events is read against the scenarios; an incident without a scenario produces one within a month.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.1: Resilience Tiers for the Enterprise*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.6: Worked Example — A Region Outage on a Saturday*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.1: Concentration Risk*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
4. DocForge enterprise cloud strategy examples (2026). *An exit plan the auditors accepted, and a region outage on a Saturday: illustrative assumptions (cases/exit-region-outage/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.5: Testing an Exit*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.6: Worked Example — An Exit Plan the Auditors Accepted*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.4: Portability in Practice*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
