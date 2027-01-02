# Incident Postmortem: A Region Outage on the Saturday after Black Friday

*Online ordering within tolerance, stores offline beyond their design*

2028-12-15
<a id="sec-summary"></a>

# Summary

On Saturday 25 November 2028, the day after Black Friday and one of the busiest trading days before the holidays, the retailer's primary cloud region partly failed for about seven hours [1] [2]. Tier 1 services were designed to fail over to the second EU region within 4 hours; stores could sell offline for 2 [1].

The incident commander decided to fail over after 45 minutes, when the provider's status page still gave no recovery estimate. Online ordering ran in the second region **2 hours 50 minutes** after the first alert, within its 4-hour tolerance. Stores ran offline for **3 hours 20 minutes**, beyond their 2-hour design [1]. The tolerance for store sales was kept only because tills kept selling offline.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 0m |
| Time to mitigate | Detected → Mitigated | 3h 20m |
| Time to resolve | Mitigated → Resolved | 3d 12h 58m |
| Total duration | Started → Resolved | 3d 16h 18m |
| Impact duration | Started → Mitigated | 3h 20m |

Mitigation is recorded when stores came back online with central systems, resolution when failback to the primary region completed.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

<a id="tbl-impact"></a>**Table 2.** Important business services against their tolerances [1] [2]

| Business service | Tolerance | Result |
| :--- | :--- | :--- |
| Online ordering | 4 hours | Recovered in 2 hours 50 minutes |
| Store sales | 2 hours | Kept by offline selling; stores offline 3 hours 20 minutes |
| Click and collect | 8 hours | Running at 3 hours 20 minutes |
| Store replenishment | 24 hours | About six hours late |

- **Store revenue.** Customers who left, at tills selling offline and slowly, cost an estimated **3 % of the day's store revenue** [1].
- **Fraud risk.** Offline card limits had been set for short outages. The payment team raised them for the afternoon after a risk decision, accepting some fraud risk [1].

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 3.** Factors and the information available

| Factor | What the design assumed | What was true |
| :--- | :--- | :--- |
| Offline design | Most outages end within 2 hours | A regional failover takes up to 4; stores waited for it [1] |
| Card limits | Set for short outages | The afternoon needed more, decided under pressure [1] |
| Decision | Wait for the provider's estimate | No estimate came; 45 minutes passed before the decision [1] |
| Prices | Scheduled prices held 72 hours ahead | Held: the afternoon's prices were in the stores [3] [1] |

<a id="fig-failover"></a>

![Elements: Provider status (system, external), Incident commander (person), Second region (container), Stores (system, external). Relations: related; related; related; related; Degraded, no estimate; Fail over tier 1 at 0:45; Tier 0 healthy at 1:10; Stay offline; Tier 1 running at 2:50; Back online at 3:20.](draft_files/diagram-1.svg)

Figure 1. Sequence diagram: The failover decision and the stores

<a id="sec-root_causes"></a>

# Root Causes

**The offline design was shorter than the recovery design.** Stores were designed to sell offline for 2 hours; the central systems they reconnect to were designed to recover in 4. A regional failover within its objective was always going to leave stores offline beyond their design [4] [1]. The continuity plan had recorded the gap and accepted it on the reasoning that most outages end sooner.

**The trigger waited for the provider.** The procedure said to fail over when the provider gave no estimate, but not how long to wait for one. Forty-five minutes of the 3 hours 20 minutes went to waiting [1].

<a id="sec-trigger"></a>

# Trigger

A partial failure of storage and compute in the provider's primary region, from about 10:12 to 17:17 [1] [2].

<a id="sec-resolution"></a>

# Resolution

Identity, DNS and transit were confirmed healthy in the second region at 1:10 from the first alert; the order platform, stock service and payment reconciliation ran there at 2:50, and click and collect and the stores' central systems at 3:20 [1]. The external key manager in the colocation sites was not affected [2]. The primary region recovered at 7:05; failback took place in a planned window on Tuesday night [1].

<a id="sec-detection"></a>

# Detection

Alerts on order platform latency and storage errors fired at once, and the on-call platform engineer declared a major incident 18 minutes later [1].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 4.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| RO-02 · Failover of tier 1 decided after 30 minutes without a provider recovery estimate; verified by the next regional failover exercise | P0 · Process |
| RO-01 · Store offline design extended from 2 to 4 hours: offline card limits, cached data and procedures sized for 4 hours; verified by a store isolation test of 4 hours | P1 · Prevent |
| RO-03 · Offline card limits for long outages agreed in advance per country, with the fraud risk accepted before it is needed; verified by the payment team's yearly review | P1 · Process |
| RO-04 · Stores told the expected time back online at failover, not only to stay offline; verified in the next exercise | P2 · Mitigate |
| RO-05 · The board report records breaches of design limits as well as of tolerances; verified by the yearly resilience report | P2 · Process |

<a id="tbl-postmortem-action-owners"></a>**Table 5.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| RO-02 | Head of cloud platform | 2028-12-12 | Done | CP-512 |
| RO-01 | Head of store operations | 2029-06-30 | Open | ST-640 |
| RO-03 | Head of payments | 2029-03-31 | Open | PAY-219 |
| RO-04 | Head of store operations | 2029-01-31 | Open | ST-641 |
| RO-05 | Head of cloud platform | 2029-01-31 | Done | CP-513 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The failover worked as tested: tier 0 first, tier 1 within its objective [1].
- The regional failover test of 2027, retested after it missed, made the day routine for the platform team [5].
- Prices for the afternoon were cached in the stores [1].

<a id="sec-went_wrong"></a>

## What went wrong

- Stores were told to stay offline without being told for how long.
- Card limits were decided under pressure, not in advance.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The outage was partial; identity and transit were healthy in the second region.
- It was a Saturday and not Black Friday itself.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 6.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| +0:00 10:12+01:00 | Alerts on order platform latency and storage errors in the primary region | Monitoring |
| +0:00 10:12+01:00 | Stores lose central systems; tills switch to offline mode | Store systems |
| +0:18 10:30+01:00 | Major incident declared by the on-call platform engineer; incident commander appointed | Incident record |
| +0:29 10:41+01:00 | Provider status page reports degraded storage and compute in the region with no recovery estimate | Provider status page |
| +0:45 10:57+01:00 | Incident commander decides to fail over tier 1 services to the second EU region | Incident record |
| +1:10 11:22+01:00 | Identity; DNS and transit confirmed healthy in the second region | Incident record |
| +1:28 11:40+01:00 | Stores told to stay in offline mode until central systems answer | Store operations message |
| +2:03 12:15+01:00 | Payment team raises offline card limits for the afternoon after a risk decision by the head of payments | Payment team log |
| +2:50 13:02+01:00 | Order platform; stock service and payment reconciliation running in the second region | Incident record |
| +3:20 13:32+01:00 | Click and collect running; stores back online with central systems | Store systems |
| +7:05 17:17+01:00 | Primary region recovered; failback planned for Tuesday night | Provider status page |
| +8:08 18:20+01:00 | Replenishment runs complete about six hours late | Replenishment log |
| +84:48 2028-11-28 23:00+01:00 | Failback to the primary region starts in a planned window | Change record |
| +88:18 2028-11-29 02:30+01:00 | Failback complete; all tier 1 services in the primary region | Change record |

<a id="sec-supporting_information"></a>

# Supporting Information

The board report praised the failover, recorded that the offline design had been exceeded, and funded the longer offline design. The 2-hour tolerance for store sales was kept [1]. The review set the store offline design to 4 hours and the failover trigger to 30 minutes without a provider estimate [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.6: Worked Example — A Region Outage on a Saturday*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
2. DocForge enterprise cloud strategy examples (2026). *An exit plan the auditors accepted, and a region outage on a Saturday: illustrative assumptions (cases/exit-region-outage/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 8.6: Worked Example — A Standard Kit for 220 Stores*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch08-edge-stores-and-workplace-infrastructure.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.2: Regions, Zones and Provider Outages*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.5: Proving Resilience*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
