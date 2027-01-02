# Systems That Serve a Site's Operation Run on the Site and Synchronize with the Cloud

2025-12-02
<a id="sec-context"></a>

# Context and Problem Statement

Quillmere Retail Group's draft infrastructure strategy of November 2025 set seven principles, the first of which is "cloud by default". Applied to the 150 applications, it produced 14 exception requests. Nine came from store systems that must keep running without the network [1] [2].

Stores must keep selling for two hours without the network; that is the impact tolerance of store sales [3]. The 220 stores ran tills with offline mode, one or two back-office servers, scanners and label printers, on 260 servers of seven hardware models bought over nine years [3] [4]. The design authority's review on 25 November 2025 found that cloud by default would push those systems into a region that a store cannot reach when its circuit fails [1] [2].

Where should the systems that serve a site's operation run, and how is that decided for each application?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- Store sales keep working for two hours without the network [3].
- One rule instead of a growing list of exceptions: many exceptions to one principle mean the principle is wrong [5].
- One standard store platform, centrally managed, instead of 260 servers of seven models [4].
- A cost per store the store estate can carry in all 220 stores.
- Everything that does not need the store stays central and follows cloud by default.

<a id="sec-options"></a>

# Considered Options

- Cloud by default with an exception per store system
- An edge principle: site functions run on a standard store kit and synchronize with the cloud
- The primary provider's hybrid stack in every store

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "An edge principle: site functions run on a standard store kit and synchronize with the cloud", because it keeps store sales within their tolerance with one rule, one platform and a cost per store below the alternatives.

- **The principle.** Systems that serve a site's operation run on the site and synchronize with the cloud. It becomes IP-02 of the infrastructure principles, approved with the strategy [1].
- **The test.** Each application owner answers the autonomy test of the placement policy: must the application keep working for two hours without the network? A yes places it at the edge [6].
- **The platform.** Edge workloads run only on the standard store kit, centrally managed, never on a store-specific server; the kit is piloted in 12 stores in 2026 [7] [2].
- **What stays central.** Planning, reporting and analytics of the store systems stay in the cloud. Five store applications, such as store reporting, move to the cloud because they do not need to run offline [8].
- **Warehouses.** The two warehouse management systems bound to the ERP go to colocation with it until it is retired, as a recorded exception [8].

<a id="fig-edge"></a>

![In a store, tills and handheld scanners use the store kit, which runs the till back end, local stock and prices, and scanning. The store kit synchronizes sales and stock with the primary cloud when the network is up. The primary cloud runs price planning, store reporting and analytics, and sends planned prices to the kit.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: What runs in the store and what stays central

<a id="sec-consequences"></a>

## Consequences

- Good, because the nine store exceptions disappear and five exceptions remain in the whole estate [1] [2].
- Good, because the store estate moves to one platform that is updated centrally, not visited [7].
- Neutral, because the edge becomes a place the platform teams run, with its own team and lifecycle [9].
- Bad, because a function that is wrongly answered in the test lands in the wrong place; the answer depends on the owner's view of the whole application.

<a id="sec-confirmation"></a>

## Confirmation

- The design authority reviews every store and warehouse placement against the test answers.
- Each pilot store runs a monthly test with the WAN disconnected for two hours.
- The January strategy review counts exceptions per principle [5].

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-exceptions"></a>

## Cloud by default with an exception per store system

- Good, because the principles stay as drafted.
- Bad, because nine exceptions to one principle say the principle does not fit stores; each exception would be argued and renewed on its own [5].
- Bad, because the exceptions keep the store servers as they are, seven models over nine years [4].

<a id="sec-option-edge"></a>

## An edge principle with a standard store kit

- Good, because one rule settles every store system and keeps stores selling offline [1].
- Good, because one kit replaces seven server models [7].
- Bad, because the kit must be designed, piloted and rolled out with the store refurbishments.

<a id="sec-option-hybrid"></a>

## The primary provider's hybrid stack in every store

- Good, because store workloads would use the same services as the cloud.
- Bad, because its smallest configuration costs more per store per year than the whole store kit planned [10].
- Bad, because it ties 220 stores to the primary provider's hardware, against the exit posture of the strategy.

<a id="sec-more"></a>

# More Information

*The decision above stands as accepted on 2 December 2025. The note below was appended on 14 July 2026, when the principles and the placement policy changed; nothing above it was edited.*

**Note of 14 July 2026.** On Thursday 18 June 2026 a pilot store lost its WAN circuit during a price change. Label printing stopped, and staff could not relabel promotions for three hours [8] [2].

The price-label application had been placed in the cloud. Its owner had answered the autonomy test for the application as a whole: price changes are planned centrally, so the application does not need to run offline. That was true of planning and false of printing. The store needed to print labels for prices already planned, whatever the network did [8].

The test now asks about each function, not each application. Label printing runs on the store kit, with central planning in the cloud; the infrastructure principles 1.1 and the placement policy changed the same day [8] [2]. The design authority asked the owners of the other four store applications placed in the cloud to answer the test again per function. None of them changed place [2].

The incident was cheap because it happened in a pilot store. It would have been repeated in 220 stores at the first regional WAN outage after the rollout.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.6: Worked Example — Writing the Retailer's Infrastructure Strategy on Four Pages*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
2. DocForge enterprise cloud strategy examples (2026). *An infrastructure strategy on four pages and a place for 150 applications: illustrative assumptions (cases/infrastructure-strategy/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 8.1: Edge as a Place to Run Workloads*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch08-edge-stores-and-workplace-infrastructure.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 8.2: Store and Warehouse Infrastructure*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch08-edge-stores-and-workplace-infrastructure.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.3: Principles for Cloud and Infrastructure*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 5.5: A Placement Policy*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch05-workload-placement-strategy.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 8.6: Worked Example — A Standard Kit for 220 Stores*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch08-edge-stores-and-workplace-infrastructure.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 5.6: Worked Example — Placing 150 Applications*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch05-workload-placement-strategy.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 5.2: Public, Private, Hybrid and Edge*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch05-workload-placement-strategy.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 7.4: Hybrid Stacks from Public Providers*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch07-private-and-hybrid-cloud.qmd
