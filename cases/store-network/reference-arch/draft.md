# Reference Architecture: Store Site, WAN and Hubs

*What every store, warehouse and hub is made of after the private circuits, and what a site must prove before it relies on a path*

2028-01-28
<a id="sec-purpose_and_scope"></a>

# Purpose and Scope

This reference architecture describes what every Quillmere Retail Group store, warehouse and office site is made of on the new WAN, and the hubs that join them to the clouds, the partners and the internet. It applies to the 220 stores, the 4 warehouses, the headquarters, the 9 country offices and the call centre [1] [2].

It replaces the private circuits from one carrier per country, at 20 Mbit/s and without backup, and the hub roles that sat in the primary data centre [2] [3].

This document follows [TOGAF Standard, 10th Edition, building blocks and the Enterprise Continuum](https://www.opengroup.org/togaf) and [C4 model](https://c4model.com). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-problem_and_context"></a>

# Problem and Context

In 2025 a carrier outage of five hours in one country stopped card payments in 31 stores, because offline card limits were set to zero [4]. Store traffic to the collaboration suite went to the data centre and back out, adding about 40 ms, and central internet links ran at 90% in peak hours [5]. The data centre that carried all of it closes in June 2028 [3] [6].

The main store contract ends at the end of 2027, with an early exit fee of about 1.2 million euros; the acquired stores' contracts end in 2026 [2]. Stores must sell for two hours without the network [2].

<a id="sec-principles_applied"></a>

# Principles Applied

- **Store traffic breaks out locally.** Store traffic goes to cloud and SaaS through local breakout, inspected in the cloud, and no longer through the data centre; this is the first of the six network principles [7].
- **Every link is encrypted.** All WAN links are encrypted, private circuits and interconnects included [3].
- **Sites run what serves their operation.** Stores keep selling offline; the network design supports that, it does not replace it [4].
- **Policy is the retailer's.** The provider runs the platform; the retailer owns policy, addresses and the source of truth [8].

<a id="sec-architecture_overview"></a>

# Architecture Overview

<a id="tbl-standard"></a>**Table 1.** The store standard [2]

| Element | Standard |
| :--- | :--- |
| Transport | Fibre or broadband (100-500 Mbit/s) plus 5G cellular backup; two fixed links in the 12 largest stores |
| Overlay | SD-WAN, co-managed: provider runs platform, retailer owns policy |
| Breakout | Local, through security service edge for web and SaaS; payment to processors by defined paths |
| Hubs | Colocation hubs, two metros by month 24, and SD-WAN gateways in two cloud regions |
| Resilience | Network equipment on UPS; offline card limits set per country; monthly failover tests |

<a id="fig-overview"></a>

![In the store, the SD-WAN router carries traffic from the seven-segment site template over fibre and a 5G backup. Web and SaaS traffic breaks out locally through the security service edge of a second vendor. Other traffic goes through encrypted tunnels to the SD-WAN hubs in two colocation metros, which reach the primary cloud over interconnects and the partners through an exchange. The source of truth holds the intended state of every site and feeds the SD-WAN policy.](draft_files/diagram-1.svg)

Figure 1. Container diagram: A store site on the new WAN and the hubs behind it

<a id="sec-hubs"></a>

## The hubs

<a id="tbl-hubs"></a>**Table 2.** Hub roles before and after [3]

| Role | Before | After (month 24) |
| :--- | :--- | :--- |
| Cloud interconnects | One 1 Gbit/s link from the data centre | Two 10 Gbit/s links from each of two colocation hubs, two provider locations |
| Second cloud | Internet tunnels | Exchange connection from the primary hub until the analytics move in 2027 |
| Store WAN hub | Data centre | SD-WAN hubs in both colocation sites and gateways in two cloud regions |
| Partners | 14 private links into the data centre | 9 through the exchange, 5 moved to APIs over the internet |
| Remote access | VPN in the data centre | Zero trust access for users; VPN for 40 administrators until month 28 |

<a id="fig-site-hubs"></a>

![A store holds an SD-WAN router with a fibre line and a 5G backup. It reaches two colocation hubs in two metros, each with an SD-WAN hub and two 10 Gbit/s encrypted interconnects to the primary cloud, and the cloud regions host SD-WAN gateways.](draft_files/diagram-2.svg)

Figure 2. Deployment diagram: A store, the two hubs and the primary cloud

Each of the retailer's 42 cloud accounts, and every account vended since, takes its network from its region's transit hub; traffic between production and non-production, and all internet egress, is inspected [9].

<a id="sec-offline"></a>

## Offline operation

Both paths can fail at once. Tills then sell offline within card limits that the payment team sets per country, and the router, switches and access points stay on battery for the two-hour offline design [2]. Monthly failover tests pull the fixed line in each store and check that card payments, the store kit and handhelds keep working over cellular [2].

<a id="sec-architecture_building_blocks"></a>

# Architecture Building Blocks

<a id="tbl-reference-abbs"></a>**Table 3.** Architecture building blocks (ABBs) by domain

| ID | Domain | Name | Description | Owner |
| :--- | :--- | :--- | :--- | :--- |
| ABB-01 | Technology | Store transport | Two independent paths from every store: a fixed internet line and a cellular backup on another medium; two fixed lines in the largest stores | Network lead |
| ABB-02 | Technology | Overlay and policy | An overlay that steers each application over the best path and applies one policy written by the retailer for all sites | Network lead |
| ABB-03 | Technology | Local breakout with inspection | Web and SaaS traffic leaves each store locally and is inspected in a cloud security service; payment traffic follows defined paths to the processors | Deputy chief information security officer |
| ABB-04 | Technology | Network hubs | Hubs that join the store WAN; the clouds; the partners and the internet; in two metros so that one hub can fail | Network lead |
| ABB-05 | Technology | Cloud interconnects | Dedicated encrypted links from each hub to two provider locations of the primary cloud | Network lead |
| ABB-06 | Technology | Site template | The seven segments every store and site uses; payment terminals in their own segment | Network architect |
| ABB-07 | Technology | Offline operation | What a store does when both paths fail: tills sell offline within card limits set per country; network equipment on battery | Head of store operations |
| ABB-08 | Technology | Remote access | Zero trust access for users and partners through the central identity; privileged access for administrators | Deputy chief information security officer |
| ABB-09 | Technology | Source of truth | The intended state of every site and device with its address; changes are made from it and drift is reported | Network architect |

<a id="sec-solution_building_blocks"></a>

# Solution Building Blocks

The products are chosen in the carrier tender of three lots: fixed access, cellular backup and managed SD-WAN [10].

<a id="tbl-reference-sbbs"></a>**Table 4.** Solution building blocks (SBBs)

| ID | Name | Realises | Standard | Lifecycle | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| SBB-01 | Fibre or broadband with 5G backup | ABB-01 | — | Current | Network lead |
| SBB-02 | Co-managed SD-WAN | ABB-02, ABB-04 | — | Current | Managed service provider for stores |
| SBB-03 | Security service edge from a second vendor | ABB-03 | — | Current | Deputy chief information security officer |
| SBB-04 | Two colocation hubs | ABB-04, ABB-05 | — | Current | Network lead |
| SBB-05 | Two 10 Gbit/s links per hub | ABB-05 | — | Current | Network lead |
| SBB-06 | Store network equipment on UPS | ABB-07 | — | Current | Store technology lead |
| SBB-07 | Open-source source of truth | ABB-06, ABB-09 | — | Current | Network architect |
| SBB-08 | Private circuits per country | ABB-01 | — | Retired | Network lead |
| SBB-09 | VPN concentrators in the data centre | ABB-08 | — | Containment | Network lead |
| SBB-10 | Zero trust access through the central identity | ABB-08 | — | Current | Deputy chief information security officer |

<a id="sec-abb_coverage"></a>

## ABB Coverage

<a id="tbl-reference-coverage"></a>**Table 5.** ABB coverage by solution building blocks

| ABB ID | ABB Name | Domain | Realising SBBs | Coverage |
| :--- | :--- | :--- | :--- | :--- |
| ABB-01 | Store transport | Technology | SBB-01, SBB-08 | Current |
| ABB-02 | Overlay and policy | Technology | SBB-02 | Current |
| ABB-03 | Local breakout with inspection | Technology | SBB-03 | Current |
| ABB-04 | Network hubs | Technology | SBB-02, SBB-04 | Current |
| ABB-05 | Cloud interconnects | Technology | SBB-04, SBB-05 | Current |
| ABB-06 | Site template | Technology | SBB-07 | Current |
| ABB-07 | Offline operation | Technology | SBB-06 | Current |
| ABB-08 | Remote access | Technology | SBB-09, SBB-10 | Current |
| ABB-09 | Source of truth | Technology | SBB-07 | Current |

<a id="sec-key_decisions"></a>

# Key Decisions

<a id="tbl-decisions"></a>**Table 6.** Key decisions

| Decision | Choice | Reason |
| :--- | :--- | :--- |
| Sourcing of network and security | SD-WAN from the provider's platform, security service edge from another vendor | Keep network and security sourcing separate [11] |
| Operation | Co-management | The retailer keeps policy, addresses and the source of truth [8] |
| Hub location | Existing colocation site and a second metro | One hub can fail; the data centre closes [3] |
| Payment path to the processor | Exchange connection, temporary encrypted tunnel while the processor provisions it | The processor confirmed its exchange link only in month 22 [3] |
| Rollout order | 40 acquired stores, then 60 stores for wave 3, then refurbishments, then the rest | Contract dates and the migration waves [2] |

<a id="sec-quality_attributes"></a>

# Quality Attributes

<a id="tbl-quality"></a>**Table 7.** Quality attributes

| Attribute | Target | Result after rollout |
| :--- | :--- | :--- |
| Capacity per store | 100 to 500 Mbit/s | From 20 Mbit/s to 100-500 Mbit/s [2] |
| Latency to the collaboration suite | No detour through a data centre | About 40 ms lower [2] |
| Availability of card payments | Two paths and offline limits | Measured in 2028 |
| Cost | Store WAN about 2.9 million euros a year | From about 4.1 million [2] |
| Repair | Store links repaired within 8 hours | In the access contracts [10] |

<a id="sec-variations_and_options"></a>

# Variations and Options

- **Largest stores.** The 12 largest stores have two fixed links as well as cellular [2].
- **Long fibre lead times.** Where fibre takes more than 90 days, as for 31 stores in two countries, cellular is the primary path for up to four months [10].
- **Weak indoor signal.** An external antenna, after a signal survey, about 600 euros per store [2].
- **Warehouses.** The same overlay; the largest warehouse's robots are covered by redesigned Wi-Fi, with private cellular kept as an option for its yard [12].

<a id="sec-constraints"></a>

# Constraints

- Each store changes once: acquired stores are readdressed during their WAN move [13].
- Payment paths are approved by the payment card compliance lead [2].
- The acquired stores' contracts end in 2026; the main contract at the end of 2027 [2].

<a id="sec-conformance"></a>

# Conformance

A site conforms when its devices match their intended state in the source of truth, it follows the seven-segment template, its signal survey is on file, and its last monthly failover test passed. In 2025, 38 stores, mostly acquired ones, did not follow the template [14] [15].

**What the first 40 stores changed (version 1.1).** The failover test showed that cellular routers in back rooms had too little signal in 9 of the first 40 stores; backup would have failed there. A signal survey joined the site checklist, with external antennas where it asks for them [2]. In the first readdressed store, payment terminals held their gateway by address, and the store sold on offline card limits for three hours; site devices are now configured by name [13].

<a id="sec-governance"></a>

# Governance

The network lead owns this architecture; the network architect owns the source of truth and the address plan; the design authority approves exceptions [16]. A monthly review ranks providers by store from SD-WAN telemetry [17].

**Results at version 1.2.** All 220 stores used the new WAN by the end of 2027, with no early exit fee [2]. The 40 acquired stores moved first, in 2026, then 60 stores early for wave 3, then refurbished stores, and the rest in the last four months of 2027 [2] [6]. The second hub was live in month 24, and the remaining hub roles leave the data centre by month 28 [3].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 10.1: The Network as a Capability*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch10-enterprise-network-strategy.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 11.6: Worked Example — Replacing the Store MPLS Network*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch11-wide-area-networking.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 12.6: Worked Example — One Network Hub for Two Clouds and a Data Centre*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch12-connecting-sites-and-clouds.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 11.5: Branch Resilience and Offline Operation*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch11-wide-area-networking.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 11.3: Local Internet Breakout*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch11-wide-area-networking.qmd
6. DocForge enterprise cloud strategy examples (2026). *A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap: illustrative assumptions (cases/store-network/assumptions.yaml)*.
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 10.3: Principles and Target State*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch10-enterprise-network-strategy.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 14.2: Managed Network Services and Network as a Service*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch14-network-sourcing-and-wireless.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 12.3: Transit Hubs and Network Landing Zones*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch12-connecting-sites-and-clouds.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 14.6: Worked Example — Choosing Carriers for 220 Stores*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch14-network-sourcing-and-wireless.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 11.4: SASE and Security Service Edge as Architecture Choices*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch11-wide-area-networking.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 14.4: Private Cellular Networks*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch14-network-sourcing-and-wireless.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 13.6: Worked Example — Untangling Overlapping Addresses after the Acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch13-addressing-naming-and-network-standards.qmd
14. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 13.4: Network Standards and Reference Designs*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch13-addressing-naming-and-network-standards.qmd
15. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 13.5: Source of Truth for the Network*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch13-addressing-naming-and-network-standards.qmd
16. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 10.4: Network Architecture Governance*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch10-enterprise-network-strategy.qmd
17. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 14.5: Measuring Network Suppliers*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch14-network-sourcing-and-wireless.qmd
