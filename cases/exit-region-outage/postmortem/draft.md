---
title: "Incident Postmortem: A Region Outage on the Saturday after Black Friday"
subtitle: "Online ordering within tolerance, stores offline beyond their design"
doc_type: "postmortem"
incident_id: "MI-2028-31"
service: "Tier 1 services in the primary cloud region"
severity: "sev1"
status: "final"
authors:
  - "Incident commander"
  - "Head of cloud platform"
  - "Head of store operations"
date: "2028-12-15"
started: "2028-11-25T10:12:00+01:00"
detected: "2028-11-25T10:12:00+01:00"
mitigated: "2028-11-25T13:32:00+01:00"
resolved: "2028-11-29T02:30:00+01:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Head of cloud platform"
  reviewers:
    - "Head of payments"
    - "Deputy chief information security officer"
    - "Owners of the important business services"
  approvers:
    - "CIO"
---

# Summary {#sec-summary}

On Saturday 25 November 2028, the day after Black Friday and one of the busiest trading days before the holidays, the retailer's primary cloud region partly failed for about seven hours [@xro-handbook-19-6] [@xro-assumptions]. Tier 1 services were designed to fail over to the second EU region within 4 hours; stores could sell offline for 2 [@xro-handbook-19-6].

The incident commander decided to fail over after 45 minutes, when the provider's status page still gave no recovery estimate. Online ordering ran in the second region **2 hours 50 minutes** after the first alert, within its 4-hour tolerance. Stores ran offline for **3 hours 20 minutes**, beyond their 2-hour design [@xro-handbook-19-6]. The tolerance for store sales was kept only because tills kept selling offline.

<!-- postmortem-metrics -->

Mitigation is recorded when stores came back online with central systems, resolution when failback to the primary region completed.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

| Business service | Tolerance | Result |
| :--- | :--- | :--- |
| Online ordering | 4 hours | Recovered in 2 hours 50 minutes |
| Store sales | 2 hours | Kept by offline selling; stores offline 3 hours 20 minutes |
| Click and collect | 8 hours | Running at 3 hours 20 minutes |
| Store replenishment | 24 hours | About six hours late |

: Important business services against their tolerances [@xro-handbook-19-6] [@xro-assumptions] {#tbl-impact}

- **Store revenue.** Customers who left, at tills selling offline and slowly, cost an estimated **3 % of the day's store revenue** [@xro-handbook-19-6].
- **Fraud risk.** Offline card limits had been set for short outages. The payment team raised them for the afternoon after a risk decision, accepting some fraud risk [@xro-handbook-19-6].

# Contributing Factors {#sec-contributing_factors}

| Factor | What the design assumed | What was true |
| :--- | :--- | :--- |
| Offline design | Most outages end within 2 hours | A regional failover takes up to 4; stores waited for it [@xro-handbook-19-6] |
| Card limits | Set for short outages | The afternoon needed more, decided under pressure [@xro-handbook-19-6] |
| Decision | Wait for the provider's estimate | No estimate came; 45 minutes passed before the decision [@xro-handbook-19-6] |
| Prices | Scheduled prices held 72 hours ahead | Held: the afternoon's prices were in the stores [@xro-handbook-8-6] [@xro-handbook-19-6] |

: Factors and the information available {#tbl-factors}

```diagram
type: sequence
id: fig-failover
title: "The failover decision and the stores"
participants:
  - {id: prov, kind: system, label: "Provider status", external: true}
  - {id: ic, kind: person, label: "Incident commander"}
  - {id: plat, kind: container, label: "Second region"}
  - {id: stores, kind: system, label: "Stores", external: true}
messages:
  - {from: prov, to: ic, label: "Degraded, no estimate"}
  - {from: ic, to: plat, label: "Fail over tier 1 at 0:45"}
  - {from: plat, to: ic, label: "Tier 0 healthy at 1:10", kind: reply}
  - {from: ic, to: stores, label: "Stay offline"}
  - {from: plat, to: ic, label: "Tier 1 running at 2:50", kind: reply}
  - {from: plat, to: stores, label: "Back online at 3:20"}
```

# Root Causes {#sec-root_causes}

**The offline design was shorter than the recovery design.** Stores were designed to sell offline for 2 hours; the central systems they reconnect to were designed to recover in 4. A regional failover within its objective was always going to leave stores offline beyond their design [@xro-handbook-19-2] [@xro-handbook-19-6]. The continuity plan had recorded the gap and accepted it on the reasoning that most outages end sooner.

**The trigger waited for the provider.** The procedure said to fail over when the provider gave no estimate, but not how long to wait for one. Forty-five minutes of the 3 hours 20 minutes went to waiting [@xro-handbook-19-6].

# Trigger {#sec-trigger}

A partial failure of storage and compute in the provider's primary region, from about 10:12 to 17:17 [@xro-handbook-19-6] [@xro-assumptions].

# Resolution {#sec-resolution}

Identity, DNS and transit were confirmed healthy in the second region at 1:10 from the first alert; the order platform, stock service and payment reconciliation ran there at 2:50, and click and collect and the stores' central systems at 3:20 [@xro-handbook-19-6]. The external key manager in the colocation sites was not affected [@xro-assumptions]. The primary region recovered at 7:05; failback took place in a planned window on Tuesday night [@xro-handbook-19-6].

# Detection {#sec-detection}

Alerts on order platform latency and storage errors fired at once, and the on-call platform engineer declared a major incident 18 minutes later [@xro-handbook-19-6].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The failover worked as tested: tier 0 first, tier 1 within its objective [@xro-handbook-19-6].
- The regional failover test of 2027, retested after it missed, made the day routine for the platform team [@xro-handbook-19-5].
- Prices for the afternoon were cached in the stores [@xro-handbook-19-6].

## What went wrong {#sec-went_wrong}

- Stores were told to stay offline without being told for how long.
- Card limits were decided under pressure, not in advance.

## Where we got lucky {#sec-got_lucky}

- The outage was partial; identity and transit were healthy in the second region.
- It was a Saturday and not Black Friday itself.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

The board report praised the failover, recorded that the offline design had been exceeded, and funded the longer offline design. The 2-hour tolerance for store sales was kept [@xro-handbook-19-6]. The review set the store offline design to 4 hours and the failover trigger to 30 minutes without a provider estimate [@xro-handbook-19-6].
