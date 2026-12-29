---
title: "Systems That Serve a Site's Operation Run on the Site and Synchronize with the Cloud"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2025-12-02"
decision_makers:
  - "Chief architect"
  - "Head of cloud platform"
consulted:
  - "Head of store operations"
  - "Store technology lead"
  - "Network lead"
  - "Deputy chief information security officer"
  - "Managed service provider for stores"
informed:
  - "CIO"
  - "Application owners of store and warehouse systems"
tags:
  - "placement"
  - "edge"
  - "stores"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

Quillmere Retail Group's draft infrastructure strategy of November 2025 set seven principles, the first of which is "cloud by default". Applied to the 150 applications, it produced 14 exception requests. Nine came from store systems that must keep running without the network [@is-handbook-1-6] [@is-assumptions].

Stores must keep selling for two hours without the network; that is the impact tolerance of store sales [@is-handbook-8-1]. The 220 stores ran tills with offline mode, one or two back-office servers, scanners and label printers, on 260 servers of seven hardware models bought over nine years [@is-handbook-8-1] [@is-handbook-8-2]. The design authority's review on 25 November 2025 found that cloud by default would push those systems into a region that a store cannot reach when its circuit fails [@is-handbook-1-6] [@is-assumptions].

Where should the systems that serve a site's operation run, and how is that decided for each application?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- Store sales keep working for two hours without the network [@is-handbook-8-1].
- One rule instead of a growing list of exceptions: many exceptions to one principle mean the principle is wrong [@is-handbook-1-3].
- One standard store platform, centrally managed, instead of 260 servers of seven models [@is-handbook-8-2].
- A cost per store the store estate can carry in all 220 stores.
- Everything that does not need the store stays central and follows cloud by default.

# Considered Options {#sec-options}

- Cloud by default with an exception per store system
- An edge principle: site functions run on a standard store kit and synchronize with the cloud
- The primary provider's hybrid stack in every store

# Decision Outcome {#sec-outcome}

Chosen option: "An edge principle: site functions run on a standard store kit and synchronize with the cloud", because it keeps store sales within their tolerance with one rule, one platform and a cost per store below the alternatives.

- **The principle.** Systems that serve a site's operation run on the site and synchronize with the cloud. It becomes IP-02 of the infrastructure principles, approved with the strategy [@is-handbook-1-6].
- **The test.** Each application owner answers the autonomy test of the placement policy: must the application keep working for two hours without the network? A yes places it at the edge [@is-handbook-5-5].
- **The platform.** Edge workloads run only on the standard store kit, centrally managed, never on a store-specific server; the kit is piloted in 12 stores in 2026 [@is-handbook-8-6] [@is-assumptions].
- **What stays central.** Planning, reporting and analytics of the store systems stay in the cloud. Five store applications, such as store reporting, move to the cloud because they do not need to run offline [@is-handbook-5-6].
- **Warehouses.** The two warehouse management systems bound to the ERP go to colocation with it until it is retired, as a recorded exception [@is-handbook-5-6].

```diagram
type: dataflow
id: fig-edge
title: "What runs in the store and what stays central"
orientation: portrait
alt: "In a store, tills and handheld scanners use the store kit, which runs the till back end, local stock and prices, and scanning. The store kit synchronizes sales and stock with the primary cloud when the network is up. The primary cloud runs price planning, store reporting and analytics, and sends planned prices to the kit."
elements:
  - {id: till, kind: external, label: "Tills and handhelds", at: [0, 0]}
  - {id: kit, kind: process, label: "1. Store kit services", at: [1, 0]}
  - {id: local, kind: store, label: "D1 Local stock and prices", at: [1, 1]}
  - {id: sync, kind: process, label: "2. Synchronize", at: [2, 0]}
  - {id: cloud, kind: external, label: "Primary cloud services", at: [3, 0]}
relations:
  - {from: till, to: kit, label: "Sales and scans"}
  - {from: kit, to: local, label: "Reads and writes"}
  - {from: kit, to: sync, label: "Sales, stock moves"}
  - {from: sync, to: cloud, label: "When the network is up"}
  - {from: cloud, to: sync, label: "Planned prices"}
```

## Consequences {#sec-consequences}

- Good, because the nine store exceptions disappear and five exceptions remain in the whole estate [@is-handbook-1-6] [@is-assumptions].
- Good, because the store estate moves to one platform that is updated centrally, not visited [@is-handbook-8-6].
- Neutral, because the edge becomes a place the platform teams run, with its own team and lifecycle [@is-handbook-5-2].
- Bad, because a function that is wrongly answered in the test lands in the wrong place; the answer depends on the owner's view of the whole application.

## Confirmation {#sec-confirmation}

- The design authority reviews every store and warehouse placement against the test answers.
- Each pilot store runs a monthly test with the WAN disconnected for two hours.
- The January strategy review counts exceptions per principle [@is-handbook-1-3].

# Pros and Cons of the Options {#sec-pros-cons}

## Cloud by default with an exception per store system {#sec-option-exceptions}

- Good, because the principles stay as drafted.
- Bad, because nine exceptions to one principle say the principle does not fit stores; each exception would be argued and renewed on its own [@is-handbook-1-3].
- Bad, because the exceptions keep the store servers as they are, seven models over nine years [@is-handbook-8-2].

## An edge principle with a standard store kit {#sec-option-edge}

- Good, because one rule settles every store system and keeps stores selling offline [@is-handbook-1-6].
- Good, because one kit replaces seven server models [@is-handbook-8-6].
- Bad, because the kit must be designed, piloted and rolled out with the store refurbishments.

## The primary provider's hybrid stack in every store {#sec-option-hybrid}

- Good, because store workloads would use the same services as the cloud.
- Bad, because its smallest configuration costs more per store per year than the whole store kit planned [@is-handbook-7-4].
- Bad, because it ties 220 stores to the primary provider's hardware, against the exit posture of the strategy.

# More Information {#sec-more}

*The decision above stands as accepted on 2 December 2025. The note below was appended on 14 July 2026, when the principles and the placement policy changed; nothing above it was edited.*

**Note of 14 July 2026.** On Thursday 18 June 2026 a pilot store lost its WAN circuit during a price change. Label printing stopped, and staff could not relabel promotions for three hours [@is-handbook-5-6] [@is-assumptions].

The price-label application had been placed in the cloud. Its owner had answered the autonomy test for the application as a whole: price changes are planned centrally, so the application does not need to run offline. That was true of planning and false of printing. The store needed to print labels for prices already planned, whatever the network did [@is-handbook-5-6].

The test now asks about each function, not each application. Label printing runs on the store kit, with central planning in the cloud; the infrastructure principles 1.1 and the placement policy changed the same day [@is-handbook-5-6] [@is-assumptions]. The design authority asked the owners of the other four store applications placed in the cloud to answer the test again per function. None of them changed place [@is-assumptions].

The incident was cheap because it happened in a pilot store. It would have been repeated in 220 stores at the first regional WAN outage after the rollout.
