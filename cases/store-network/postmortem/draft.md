# Incident Postmortem: Payment Terminals in the First Readdressed Store

*A store that moved to its own address range, and terminals that still knew the old gateway by address*

2026-11-13
<a id="sec-summary"></a>

# Summary

On the night of Monday 5 October 2026 the first of the 40 acquired stores moved to the new WAN and, in the same window, from the shared 192.168.x range to its own /22 [1] [2]. The router, the store server and the store kit passed their checks. When the store opened on Tuesday, its payment terminals could not reach the store payment gateway: their configuration held the gateway's old address, not a name [1].

The store sold on offline card limits for three hours, until a temporary second address on the gateway let the terminals reconnect at 11:05 [1] [2]. The readdressing of further stores waited four weeks while the terminal vendor pushed a configuration that uses a DNS name to the terminals of all 40 acquired stores [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 10m |
| Time to mitigate | Detected → Mitigated | 2h 55m |
| Time to resolve | Mitigated → Resolved | 27d 7h 55m |
| Total duration | Started → Resolved | 27d 11h |
| Impact duration | Started → Mitigated | 3h 5m |

Mitigation is recorded when the terminals reconnected, resolution when every terminal in the acquired stores used the name.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

- **Three hours offline.** Every card payment from 08:00 to 11:05 was authorised offline within the country's limits; payments above the limit were declined and customers paid another way or left [1] [2].
- **Payment risk.** Offline payments are accepted without the issuer's answer; the payment card compliance lead counted them for the processor's reconciliation, and the store carried the risk of the few that the issuers later refused [2].
- **Four weeks of rollout.** The pause moved every remaining acquired store by four weeks. Their contracts end in 2026, so the margin before the end of the year became small [3] [1].

The offline limits did their job. In 2025 a carrier outage stopped card payments in 31 stores for five hours, because the limits were zero; the payment team had since set them per country [4] [3].

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 2.** Factors and the information available

| Factor | What the plan assumed | What was true |
| :--- | :--- | :--- |
| Configuration | Site devices use the store's names, like the store server | Payment terminals held the gateway's address in their own configuration [1] |
| Ownership | The network team knows every device in the payment segment | The terminals' configuration was the vendor's, outside the source of truth [2] |
| Testing | A gateway that answers at its new address means payments work | Nobody made a card payment before the window closed [2] |
| Template | The acquired store follows the seven-segment template | Most of the 38 stores off the template were acquired ones; their payment segment was set up years before [5] |

<a id="fig-terminal"></a>

![A terminal authorises online while it reaches the store payment gateway. When the gateway does not answer, it authorises offline within the country's limit and declines payments above it. When the gateway answers again, it forwards the offline payments and returns to online. On 6 October the gateway answered at its new address, but the terminals looked for the old one until a temporary address was added.](draft_files/diagram-1.svg)

Figure 1. State machine diagram: A payment terminal's modes during the move

<a id="sec-root_causes"></a>

# Root Causes

**A device held an address where it needed a name.** Readdressing a store changes every address in it. Anything that knows a service by address breaks; anything that knows it by name follows. The terminals were the one device in the store that nobody had designed [1].

**The test plan checked the network, not the payment.** The window closed when the router, the server and the kit answered. A card payment from a terminal would have shown the fault at 01:30, with the old router still in the back room [2].

**The vendor's configuration sat outside the source of truth.** The source of truth held the store's segments and addresses, loaded from discovery and the template. It did not hold what the terminals were configured to reach [6] [2].

<a id="sec-trigger"></a>

# Trigger

The store was readdressed as planned on the night of 5 October 2026; the first card payment at opening, 08:00 on 6 October, could not reach the gateway [2].

<a id="sec-resolution"></a>

# Resolution

The payment card compliance lead approved a temporary second address on the gateway, the old one, inside the payment segment, and the terminals reconnected at 11:05 [2]. The terminal vendor then built a configuration that resolves the gateway by DNS name and pushed it to every terminal of the 40 acquired stores by 2 November, when the temporary address was removed [1] [2].

<a id="sec-detection"></a>

# Detection

The store manager called the service desk ten minutes after opening, when every terminal showed offline mode. The monitoring saw a healthy router and a healthy gateway; nothing measured whether terminals reached the gateway [2].

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 3.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| TA-01 · Payment terminals and every site device reach services by DNS name; verified by an audit of terminal configurations before each store's move | P0 · Prevent |
| TA-02 · The migration test plan checks a card payment authorised online before the window closes, from every terminal model in the store; verified in the next five moves | P0 · Detect |
| TA-03 · Device configurations held by vendors are recorded in the source of truth with the addresses and names they use; verified by a monthly reconciliation | P1 · Process |
| TA-04 · The site technology standard adds a rule: no device configuration holds a service address; verified at the next standards review | P1 · Process |
| TA-05 · The temporary gateway address is part of the rollback plan of every readdressed store until its terminals have reconnected by name; verified by the change template | P2 · Mitigate |

<a id="tbl-postmortem-action-owners"></a>**Table 4.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| TA-01 | Store technology lead | 2026-11-02 | Done | ST-288 |
| TA-02 | Network lead | 2026-11-02 | Done | NET-171 |
| TA-03 | Network architect | 2027-01-31 | Open | NET-175 |
| TA-04 | Network lead | 2026-12-18 | Open | NET-176 |
| TA-05 | Network lead | 2026-11-02 | Done | NET-172 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- Offline card limits set per country kept the store selling [3].
- The store changed once: the WAN move and the readdressing happened in the same window, as planned [1].
- The pause came after one store, not after ten.

<a id="sec-went_wrong"></a>

## What went wrong

- The migration window closed without a card payment.
- A configuration owned by a vendor was not in the source of truth.

<a id="sec-got_lucky"></a>

## Where we got lucky

- The first store was a small one, on a Tuesday morning in October.
- The old gateway address did not clash with the new range, so the temporary address could be added at once.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 5.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -358:00 2026-09-21 10:00+02:00 | Change approved: the first acquired store moves to the new WAN and from 192.168.x to its own /22 on the night of 5 October; the payment segment is in the test plan as the gateway and router addresses | Change record |
| -10:00 2026-10-05 22:00+02:00 | Migration window opens after closing; the managed service provider swaps the router and readdresses the seven segments | Change record of the managed service provider |
| -6:30 01:30+02:00 | Window closes; the router reaches the hubs and the gateways; the store server and the store kit pass their checks | Change record of the managed service provider |
| +0:00 08:00+02:00 | The store opens; the first card payment is authorised offline because the terminal cannot reach the store payment gateway | Terminal log |
| +0:10 08:10+02:00 | The store manager calls the service desk: every terminal shows offline mode | Service desk |
| +1:20 09:20+02:00 | The network team finds that the terminals still use the old gateway address; the terminal vendor confirms the address is held in each terminal's configuration | Incident record |
| +2:15 10:15+02:00 | The payment card compliance lead approves a temporary second address on the payment gateway in the payment segment | Incident record |
| +3:05 11:05+02:00 | Terminals reconnect and authorise online; offline transactions are forwarded to the processor | Terminal log |
| +25:00 2026-10-07 09:00+02:00 | Design authority pauses the readdressing of further stores until every terminal uses a name | Design authority minutes |
| +345:00 2026-10-20 17:00+02:00 | The terminal vendor delivers a configuration that resolves the gateway by DNS name; tested on lab terminals | Vendor release note |
| +659:00 2026-11-02 19:00+02:00 | The vendor has pushed the new configuration to the terminals of all 40 acquired stores; the temporary address is removed in the first store | Change record |

<a id="sec-supporting_information"></a>

# Supporting Information

The readdressing of the remaining acquired stores resumes on 3 November 2026 with the new test plan, and the acquired stores must be on the new WAN before their contracts end in 2026 [3] [2]. The rule that site devices reach services by name goes into the technology standards for addressing and naming [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 13.6: Worked Example — Untangling Overlapping Addresses after the Acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch13-addressing-naming-and-network-standards.qmd
2. DocForge enterprise cloud strategy examples (2026). *A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap: illustrative assumptions (cases/store-network/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 11.6: Worked Example — Replacing the Store MPLS Network*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch11-wide-area-networking.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 11.5: Branch Resilience and Offline Operation*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch11-wide-area-networking.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 13.4: Network Standards and Reference Designs*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch13-addressing-naming-and-network-standards.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 13.5: Source of Truth for the Network*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch13-addressing-naming-and-network-standards.qmd
