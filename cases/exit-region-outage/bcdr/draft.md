---
title: "Continuity Plan: Leaving the Primary Cloud or Losing Its Region"
doc_type: bcdr
subtitle: "Tiers, objectives and tests for a regional failover and for an exit to another provider"
organisation: "Quillmere Retail Group"
version: "1.1.0"
status: Approved
owner: "Head of cloud platform"
review_date: "2028-06-30"
language: en
date: "2027-12-10"
diagram_style: classic
data:
  services: "data/services.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of cloud platform"
  reviewers:
    - "Exit plan owners of the 19 applications"
    - "Deputy chief information security officer"
    - "Head of store operations"
    - "Head of internal audit"
  approvers:
    - "CIO"
  history:
    - version: "1.0.0"
      date: "2027-05-28"
      author: "Head of cloud platform"
      changes: "Exit strategy, register of 7 tier 1 providers, 19 exit plans, daily exports to the European provider; regional recovery objectives per tier"
    - version: "1.1.0"
      date: "2027-12-10"
      author: "Head of cloud platform"
      changes: "After the tests of 2027: portable secrets store in the exit design; order data restore 22 hours; order platform rebuilt in four days; regional failover retested in 3 hours 35 minutes; the auditors' recommendation on payment reconciliation"
---

# Scope and Context {#sec-scope_and_context}

After the data centre exit, 19 of the retailer's 23 important-service applications depend on its primary provider; its identity service and two SaaS suppliers run in the same provider region [@xro-handbook-18-1]. The board accepted that concentration with exit plans as a condition [@xro-handbook-18-6]. In 2027 the auditors asked how the retailer would continue if the provider failed or had to be left, and guidance from its NIS2 supervisor asked the same [@xro-handbook-18-6] [@xro-assumptions].

This plan covers two ways of losing the primary cloud. A **regional failure** is met by recovery to a second EU region within 4 hours [@xro-handbook-19-2]. A **provider exit**, stressed or planned, is met by the exit plans and the European provider [@xro-handbook-18-6]. Recovery after a destructive attack runs from the recovery vault under its own plan [@xro-handbook-19-3]. The retailer is not a financial entity; it uses DORA's practices as the reference for the exit part [@xro-handbook-18-6].

<!-- standards -->

# Business Impact Analysis {#sec-business_impact_analysis}

The six important business services have impact tolerances from 2 to 24 hours; the 23 important-service applications are tier 1, and identity, the transit hubs, DNS and key management are tier 0 [@xro-handbook-19-1]. Rows are listed in recovery order: nothing in tier 1 recovers before tier 0. The maximum tolerable period of disruption is the business service's tolerance [@xro-assumptions].

<!-- bcdr-bia -->

Store sales has the shortest tolerance and the shortest design. Stores do not wait for central systems: tills sell offline for 2 hours within card limits set per country [@xro-handbook-19-2] [@xro-handbook-11-6]. The central systems behind them recover in up to 4 hours. That gap is accepted in this version on the reasoning that a full regional failure is rare and that most outages end within two hours [@xro-assumptions].

# Risk Assessment {#sec-risk_assessment}

| Threat | What it would hit | What this plan does |
| :--- | :--- | :--- |
| Loss of the primary region | Tier 0 and tier 1 services in that region | Warm standby in a second EU region; tier 0 multi-site [@xro-handbook-19-2] |
| Provider failure or forced exit | 19 of 23 important-service applications | Stressed exit to a European provider in 4 weeks [@xro-handbook-18-6] |
| Planned exit for commercial reasons | The whole estate on the provider | Planned exit in 9 months [@xro-handbook-18-6] |
| A dependency nobody listed | The rebuild elsewhere | One service rebuilt each year, rotating [@xro-handbook-18-6] |

: Threats and what the plan does about them {#tbl-risks}

# Continuity Strategies {#sec-continuity_strategies}

- **Tier 0, multi-site.** Identity, DNS, the transit hubs and key management run in both regions; the external key manager of the five most sensitive workloads runs in the retailer's own sites [@xro-handbook-19-1] [@xro-assumptions].
- **Tier 1, warm standby.** Order platform, stock service and payment reconciliation run in three zones of the primary region, with a warm standby in the second region [@xro-handbook-19-2].
- **Stores, offline.** Printed cards and handhelds carry the offline procedures; scheduled prices are held 72 hours ahead [@xro-handbook-19-4] [@xro-handbook-8-6].
- **Exit, portable core.** Order, stock and payment-related services run on Kubernetes and an open-source relational engine, and their data is exported daily in open formats to storage at a European provider, with separate credentials [@xro-handbook-18-3] [@xro-handbook-18-4] [@xro-handbook-18-6].

## The exit plan {#sec-exit}

| Element | Content |
| :--- | :--- |
| Register | 7 tier 1 providers with services, business services and exit references |
| Exit strategy | Triggers, approach per kind of exit, owner, yearly review |
| Exit plans | 19 plans; stressed exit target 4 weeks for order, stock and payment; planned exit 9 months |
| Data | Daily open-format exports to storage at a European provider, separate credentials |
| Target | European provider with managed Kubernetes and open-source databases; minimal landing zone in code |
| Tests | Yearly data restore for all 19; one service rebuild per year, rotating |

: The exit plan [@xro-handbook-18-6] {#tbl-exit}

The 7 tier 1 providers are the primary and second clouds, two colocation operators, the WAN provider, the security service edge provider and the identity service, out of 63 infrastructure contracts [@xro-handbook-18-2].

# Recovery Procedures {#sec-recovery_procedures}

**Regional failover.**

1. **Declare** a major incident when tier 1 services degrade in the primary region.
2. **Decide** to fail over when the provider gives no recovery estimate; the incident commander decides [@xro-handbook-19-6].
3. **Confirm tier 0** in the second region: identity, DNS, transit and keys.
4. **Fail over tier 1** in the order of the impact analysis; stores stay offline until central systems answer.
5. **Fail back** in a planned window, not during trading.

**Stressed exit.** The head of cloud platform invokes it on a trigger of the exit strategy. Data is restored from the daily exports, the minimal landing zone is extended from code, and order, stock and payment are rebuilt in the order of their plans [@xro-handbook-18-6].

# Roles and Communication {#sec-roles_and_communication}

| Role | Decides | Executes |
| :--- | :--- | :--- |
| Incident commander | Declaration, failover, failback | Command and statements |
| Head of cloud platform | Exit invocation | Exit programme |
| Exit plan owners | Order of rebuild within a plan | Restore and rebuild |
| Payment team | Offline card limits | Limits per country |
| Head of store operations | Messages to stores | Store instructions |

: Roles {#tbl-roles}

# Exercising and Testing {#sec-exercising_and_testing}

| Test | Date | Target | Result |
| :--- | :--- | :--- | :--- |
| Regional failover of the order platform | February 2027 | 4 hours | 5 hours 40 minutes: three manual steps and an expired certificate |
| Order data restore at the European provider | March 2027 | 24 hours | 31 hours |
| Regional failover of the order platform | August 2027 | 4 hours | 1 hour 50 minutes from the decision, after the runbook steps were automated |
| Order platform rebuild at the European provider, first attempt | September 2027 | Smoke tests | Failed on day one: secrets read from the primary provider's secrets service |
| Order platform rebuild, second attempt | October 2027 | Smoke tests | Four days, with a portable secrets store |
| Order data restore at the European provider | October 2027 | 24 hours | 22 hours |
| Regional failover of tier 1 | November 2027 | 4 hours | 3 hours 35 minutes |

: Tests of 2027 [@xro-handbook-18-5] [@xro-handbook-18-6] [@xro-handbook-19-5] [@xro-assumptions] {#tbl-tests}

The rebuild failed because secrets had been treated as configuration, not as a dependency [@xro-handbook-18-6]. The first failover missed through three manual steps and an expired certificate, which were automated and monitored before the retest [@xro-handbook-19-5].

<!-- bcdr-tests -->

Click and collect is **partial**: its failover passed, but stores could not see collection orders until the store systems reconnected [@xro-assumptions].

# Maintenance and Review {#sec-maintenance_and_review}

The auditors accepted the exit position on 3 December 2027 with one recommendation: test payment reconciliation at the European provider in 2028 [@xro-handbook-18-6] [@xro-assumptions]. The board's yearly concentration report includes the measured times for the first time [@xro-handbook-18-6]. This plan is reviewed every six months and after any test that misses its target or any major incident; the next review is due on 30 June 2028.
