---
title: "Incident Postmortem: Payment Terminals in the First Readdressed Store"
subtitle: "A store that moved to its own address range, and terminals that still knew the old gateway by address"
doc_type: "postmortem"
incident_id: "NET-2026-14"
service: "Card payments in the first acquired store on the new WAN"
severity: "sev2"
status: "final"
authors:
  - "Network lead"
  - "Store technology lead"
  - "Payment card compliance lead"
date: "2026-11-13"
started: "2026-10-06T08:00:00+02:00"
detected: "2026-10-06T08:10:00+02:00"
mitigated: "2026-10-06T11:05:00+02:00"
resolved: "2026-11-02T18:00:00+01:00"
language: "en"
diagram_style: outline
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Network lead"
  reviewers:
    - "Managed service provider for stores"
    - "Payment terminal vendor"
    - "Head of store operations"
  approvers:
    - "Deputy chief information security officer"
---

# Summary {#sec-summary}

On the night of Monday 5 October 2026 the first of the 40 acquired stores moved to the new WAN and, in the same window, from the shared 192.168.x range to its own /22 [@sn-handbook-13-6] [@sn-assumptions]. The router, the store server and the store kit passed their checks. When the store opened on Tuesday, its payment terminals could not reach the store payment gateway: their configuration held the gateway's old address, not a name [@sn-handbook-13-6].

The store sold on offline card limits for three hours, until a temporary second address on the gateway let the terminals reconnect at 11:05 [@sn-handbook-13-6] [@sn-assumptions]. The readdressing of further stores waited four weeks while the terminal vendor pushed a configuration that uses a DNS name to the terminals of all 40 acquired stores [@sn-handbook-13-6].

<!-- postmortem-metrics -->

Mitigation is recorded when the terminals reconnected, resolution when every terminal in the acquired stores used the name.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

- **Three hours offline.** Every card payment from 08:00 to 11:05 was authorised offline within the country's limits; payments above the limit were declined and customers paid another way or left [@sn-handbook-13-6] [@sn-assumptions].
- **Payment risk.** Offline payments are accepted without the issuer's answer; the payment card compliance lead counted them for the processor's reconciliation, and the store carried the risk of the few that the issuers later refused [@sn-assumptions].
- **Four weeks of rollout.** The pause moved every remaining acquired store by four weeks. Their contracts end in 2026, so the margin before the end of the year became small [@sn-handbook-11-6] [@sn-handbook-13-6].

The offline limits did their job. In 2025 a carrier outage stopped card payments in 31 stores for five hours, because the limits were zero; the payment team had since set them per country [@sn-handbook-11-5] [@sn-handbook-11-6].

# Contributing Factors {#sec-contributing_factors}

| Factor | What the plan assumed | What was true |
| :--- | :--- | :--- |
| Configuration | Site devices use the store's names, like the store server | Payment terminals held the gateway's address in their own configuration [@sn-handbook-13-6] |
| Ownership | The network team knows every device in the payment segment | The terminals' configuration was the vendor's, outside the source of truth [@sn-assumptions] |
| Testing | A gateway that answers at its new address means payments work | Nobody made a card payment before the window closed [@sn-assumptions] |
| Template | The acquired store follows the seven-segment template | Most of the 38 stores off the template were acquired ones; their payment segment was set up years before [@sn-handbook-13-4] |

: Factors and the information available {#tbl-factors}

```diagram
type: state-machine
id: fig-terminal
title: "A payment terminal's modes during the move"
alt: "A terminal authorises online while it reaches the store payment gateway. When the gateway does not answer, it authorises offline within the country's limit and declines payments above it. When the gateway answers again, it forwards the offline payments and returns to online. On 6 October the gateway answered at its new address, but the terminals looked for the old one until a temporary address was added."
states:
  - {id: start, kind: initial, at: [0, 0]}
  - {id: online, label: Online, entry: authorise with processor, at: [0, 1]}
  - {id: offline, label: Offline, entry: store payment, at: [1, 1]}
  - {id: decline, label: Declined, at: [1, 2]}
  - {id: forward, label: Forwarding, entry: send stored payments, at: [1, 0]}
transitions:
  - {from: start, to: online}
  - {from: online, to: offline, trigger: gateway not reached}
  - {from: offline, to: decline, trigger: payment, guard: above limit}
  - {from: decline, to: offline, trigger: next payment}
  - {from: offline, to: forward, trigger: gateway reached}
  - {from: forward, to: online, trigger: all forwarded}
```

# Root Causes {#sec-root_causes}

**A device held an address where it needed a name.** Readdressing a store changes every address in it. Anything that knows a service by address breaks; anything that knows it by name follows. The terminals were the one device in the store that nobody had designed [@sn-handbook-13-6].

**The test plan checked the network, not the payment.** The window closed when the router, the server and the kit answered. A card payment from a terminal would have shown the fault at 01:30, with the old router still in the back room [@sn-assumptions].

**The vendor's configuration sat outside the source of truth.** The source of truth held the store's segments and addresses, loaded from discovery and the template. It did not hold what the terminals were configured to reach [@sn-handbook-13-5] [@sn-assumptions].

# Trigger {#sec-trigger}

The store was readdressed as planned on the night of 5 October 2026; the first card payment at opening, 08:00 on 6 October, could not reach the gateway [@sn-assumptions].

# Resolution {#sec-resolution}

The payment card compliance lead approved a temporary second address on the gateway, the old one, inside the payment segment, and the terminals reconnected at 11:05 [@sn-assumptions]. The terminal vendor then built a configuration that resolves the gateway by DNS name and pushed it to every terminal of the 40 acquired stores by 2 November, when the temporary address was removed [@sn-handbook-13-6] [@sn-assumptions].

# Detection {#sec-detection}

The store manager called the service desk ten minutes after opening, when every terminal showed offline mode. The monitoring saw a healthy router and a healthy gateway; nothing measured whether terminals reached the gateway [@sn-assumptions].

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- Offline card limits set per country kept the store selling [@sn-handbook-11-6].
- The store changed once: the WAN move and the readdressing happened in the same window, as planned [@sn-handbook-13-6].
- The pause came after one store, not after ten.

## What went wrong {#sec-went_wrong}

- The migration window closed without a card payment.
- A configuration owned by a vendor was not in the source of truth.

## Where we got lucky {#sec-got_lucky}

- The first store was a small one, on a Tuesday morning in October.
- The old gateway address did not clash with the new range, so the temporary address could be added at once.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

The readdressing of the remaining acquired stores resumes on 3 November 2026 with the new test plan, and the acquired stores must be on the new WAN before their contracts end in 2026 [@sn-handbook-11-6] [@sn-assumptions]. The rule that site devices reach services by name goes into the technology standards for addressing and naming [@sn-handbook-13-6].
