# Continuity Plan: Leaving the Primary Cloud or Losing Its Region

*Tiers, objectives and tests for a regional failover and for an exit to another provider*

2027-12-10
<a id="sec-scope_and_context"></a>

# Scope and Context

After the data centre exit, 19 of the retailer's 23 important-service applications depend on its primary provider; its identity service and two SaaS suppliers run in the same provider region [1]. The board accepted that concentration with exit plans as a condition [2]. In 2027 the auditors asked how the retailer would continue if the provider failed or had to be left, and guidance from its NIS2 supervisor asked the same [2] [3].

This plan covers two ways of losing the primary cloud. A **regional failure** is met by recovery to a second EU region within 4 hours [4]. A **provider exit**, stressed or planned, is met by the exit plans and the European provider [2]. Recovery after a destructive attack runs from the recovery vault under its own plan [5]. The retailer is not a financial entity; it uses DORA's practices as the reference for the exit part [2].

This document follows [ISO 22301:2019](https://www.iso.org/standard/75106.html) and [ISO/TS 22317:2021](https://www.iso.org/standard/79073.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-business_impact_analysis"></a>

# Business Impact Analysis

The six important business services have impact tolerances from 2 to 72 hours; the 23 important-service applications are tier 1, and identity, the transit hubs, DNS and key management are tier 0 [6]. Rows are listed in recovery order: nothing in tier 1 recovers before tier 0. The maximum tolerable period of disruption is the business service's tolerance [3].

<a id="tbl-bcdr-bia"></a>**Table 1.** Business impact analysis

| Service | Tier | MTPD | RTO | RPO | Strategy |
| :--- | :--- | ---: | ---: | ---: | :--- |
| DNS and transit hubs | 0 | 2h | 1h | 0m | Multi-site |
| Identity service | 0 | 2h | 1h | 0m | Multi-site |
| Key management | 0 | 2h | 1h | 0m | Multi-site |
| Click and collect | Tier 1 | 8h | 4h | 15m | Warm standby |
| Order platform | Tier 1 | 4h | 4h | 5m | Warm standby |
| Payment reconciliation | Tier 1 | 24h | 4h | 15m | Warm standby |
| Stock service | Tier 1 | 4h | 4h | 5m | Warm standby |
| Store replenishment | Tier 1 | 24h | 12h | 24h | Backup and restore |
| Store sales in offline mode | Tier 1 | 2h | 15m | 0m | Multi-site |

Store sales has the shortest tolerance and the shortest design. Stores do not wait for central systems: tills sell offline for 2 hours within card limits set per country [4] [7]. The central systems behind them recover in up to 4 hours. That gap is accepted in this version on the reasoning that a full regional failure is rare and that most outages end within two hours [3].

<a id="sec-risk_assessment"></a>

# Risk Assessment

<a id="tbl-risks"></a>**Table 2.** Threats and what the plan does about them

| Threat | What it would hit | What this plan does |
| :--- | :--- | :--- |
| Loss of the primary region | Tier 0 and tier 1 services in that region | Warm standby in a second EU region; tier 0 multi-site [4] |
| Provider failure or forced exit | 19 of 23 important-service applications | Stressed exit to a European provider in 4 weeks [2] |
| Planned exit for commercial reasons | The whole estate on the provider | Planned exit in 9 months [2] |
| A dependency nobody listed | The rebuild elsewhere | One service rebuilt each year, rotating [2] |

<a id="sec-continuity_strategies"></a>

# Continuity Strategies

- **Tier 0, multi-site.** Identity, DNS, the transit hubs and key management run in both regions; the external key manager of the five most sensitive workloads runs in the retailer's own sites [6] [3].
- **Tier 1, warm standby.** Order platform, stock service and payment reconciliation run in three zones of the primary region, with a warm standby in the second region [4].
- **Stores, offline.** Printed cards and handhelds carry the offline procedures; scheduled prices are held 72 hours ahead [8] [9].
- **Exit, portable core.** Order, stock and payment-related services run on Kubernetes and an open-source relational engine, and their data is exported daily in open formats to storage at a European provider, with separate credentials [10] [11] [2].

<a id="sec-exit"></a>

## The exit plan

<a id="tbl-exit"></a>**Table 3.** The exit plan [2]

| Element | Content |
| :--- | :--- |
| Register | 7 tier 1 providers with services, business services and exit references |
| Exit strategy | Triggers, approach per kind of exit, owner, yearly review |
| Exit plans | 19 plans; stressed exit target 4 weeks for order, stock and payment; planned exit 9 months |
| Data | Daily open-format exports to storage at a European provider, separate credentials |
| Target | European provider with managed Kubernetes and open-source databases; minimal landing zone in code |
| Tests | Yearly data restore for all 19; one service rebuild per year, rotating |

The 7 tier 1 providers are the primary and second clouds, two colocation operators, the WAN provider, the security service edge provider and the identity service, out of 63 infrastructure contracts [12].

<a id="sec-recovery_procedures"></a>

# Recovery Procedures

**Regional failover.**

1. **Declare** a major incident when tier 1 services degrade in the primary region.
2. **Decide** to fail over when the provider gives no recovery estimate; the incident commander decides [13].
3. **Confirm tier 0** in the second region: identity, DNS, transit and keys.
4. **Fail over tier 1** in the order of the impact analysis; stores stay offline until central systems answer.
5. **Fail back** in a planned window, not during trading.

**Stressed exit.** The head of cloud platform invokes it on a trigger of the exit strategy. Data is restored from the daily exports, the minimal landing zone is extended from code, and order, stock and payment are rebuilt in the order of their plans [2].

<a id="sec-roles_and_communication"></a>

# Roles and Communication

<a id="tbl-roles"></a>**Table 4.** Roles

| Role | Decides | Executes |
| :--- | :--- | :--- |
| Incident commander | Declaration, failover, failback | Command and statements |
| Head of cloud platform | Exit invocation | Exit programme |
| Exit plan owners | Order of rebuild within a plan | Restore and rebuild |
| Payment team | Offline card limits | Limits per country |
| Head of store operations | Messages to stores | Store instructions |

<a id="sec-exercising_and_testing"></a>

# Exercising and Testing

<a id="tbl-tests"></a>**Table 5.** Tests of 2027 [14] [2] [15] [3]

| Test | Date | Target | Result |
| :--- | :--- | :--- | :--- |
| Regional failover of the order platform | February 2027 | 4 hours | 5 hours 40 minutes: three manual steps and an expired certificate |
| Order data restore at the European provider | March 2027 | 24 hours | 31 hours |
| Regional failover of the order platform | August 2027 | 4 hours | 1 hour 50 minutes from the decision, after the runbook steps were automated |
| Order platform rebuild at the European provider, first attempt | September 2027 | Smoke tests | Failed on day one: secrets read from the primary provider's secrets service |
| Order platform rebuild, second attempt | October 2027 | Smoke tests | Four days, with a portable secrets store |
| Order data restore at the European provider | October 2027 | 24 hours | 22 hours |
| Regional failover of tier 1 | November 2027 | 4 hours | 3 hours 35 minutes |

The rebuild failed because secrets had been treated as configuration, not as a dependency [2]. The first failover missed through three manual steps and an expired certificate, which were automated and monitored before the retest [15].

<a id="tbl-bcdr-tests"></a>**Table 6.** Continuity exercise record

| Service | Last test | Result |
| :--- | :--- | :--- |
| DNS and transit hubs | 2027-11-20 | Pass |
| Identity service | 2027-11-20 | Pass |
| Key management | 2027-11-20 | Pass |
| Click and collect | 2027-11-20 | Partial |
| Order platform | 2027-11-20 | Pass |
| Payment reconciliation | 2027-11-20 | Pass |
| Stock service | 2027-11-20 | Pass |
| Store replenishment | 2027-11-20 | Pass |
| Store sales in offline mode | 2027-11-30 | Pass |

Click and collect is **partial**: its failover passed, but stores could not see collection orders until the store systems reconnected [3].

<a id="sec-maintenance_and_review"></a>

# Maintenance and Review

The auditors accepted the exit position on 3 December 2027 with one recommendation: test payment reconciliation at the European provider in 2028 [2] [3]. The board's yearly concentration report includes the measured times for the first time [2]. This plan is reviewed every six months and after any test that misses its target or any major incident; the next review is due on 30 June 2028.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.1: Concentration Risk*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.6: Worked Example — An Exit Plan the Auditors Accepted*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
3. DocForge enterprise cloud strategy examples (2026). *An exit plan the auditors accepted, and a region outage on a Saturday: illustrative assumptions (cases/exit-region-outage/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.2: Regions, Zones and Provider Outages*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.3: Ransomware and Isolated Recovery*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.1: Resilience Tiers for the Enterprise*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 11.6: Worked Example — Replacing the Store MPLS Network*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch11-wide-area-networking.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.4: Continuity of Sites and Networks*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 8.6: Worked Example — A Standard Kit for 220 Stores*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch08-edge-stores-and-workplace-infrastructure.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.3: Exit Strategies and Exit Plans*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.4: Portability in Practice*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.2: Third-Party Risk for Infrastructure Providers*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.6: Worked Example — A Region Outage on a Saturday*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.5: Testing an Exit*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.5: Proving Resilience*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
