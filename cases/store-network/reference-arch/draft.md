---
title: "Reference Architecture: Store Site, WAN and Hubs"
doc_type: reference-arch
subtitle: "What every store, warehouse and hub is made of after the private circuits, and what a site must prove before it relies on a path"
name: "Store site and WAN"
domain: "technology"
version: "1.2.0"
status: approved
owner: "Network lead"
review_date: "2029-01-31"
language: en
date: "2028-01-28"
diagram_style: classic
data:
  building_blocks: "data/building_blocks.csv"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Network lead"
  reviewers:
    - "Network architect"
    - "Deputy chief information security officer"
    - "Payment card compliance lead"
    - "Managed service provider for stores"
  approvers:
    - "Chief architect"
  history:
    - version: "1.0.0"
      date: "2026-04-24"
      author: "Network lead"
      changes: "Store standard, hubs and building blocks after the carrier tender"
    - version: "1.1.0"
      date: "2026-12-18"
      author: "Network lead"
      changes: "After the first 40 stores: signal survey and external antennas in the site checklist; terminals and site devices configured by name, not address"
    - version: "1.2.0"
      date: "2028-01-28"
      author: "Network lead"
      changes: "After the rollout to all 220 stores and the second hub: results; the old circuits marked retired; the VPN concentrators in containment until month 28"
---

# Purpose and Scope {#sec-purpose_and_scope}

This reference architecture describes what every Quillmere Retail Group store, warehouse and office site is made of on the new WAN, and the hubs that join them to the clouds, the partners and the internet. It applies to the 220 stores, the 3 warehouses, the headquarters, the 9 country offices and the call centre [@sn-handbook-10-1] [@sn-handbook-11-6].

It replaces the private circuits from one carrier per country, at 20 Mbit/s and without backup, and the hub roles that sat in the primary data centre [@sn-handbook-11-6] [@sn-handbook-12-6].

<!-- standards -->

# Problem and Context {#sec-problem_and_context}

In 2025 a carrier outage of five hours in one country stopped card payments in 31 stores, because offline card limits were set to zero [@sn-handbook-11-5]. Store traffic to the collaboration suite went to the data centre and back out, adding about 40 ms, and central internet links ran at 90% in peak hours [@sn-handbook-11-3]. The data centre that carried all of it closes in June 2028 [@sn-handbook-12-6] [@sn-assumptions].

The main store contract ends at the end of 2027, with an early exit fee of about 1.2 million euros; the acquired stores' contracts end in 2026 [@sn-handbook-11-6]. Stores must sell for two hours without the network [@sn-handbook-11-6].

# Principles Applied {#sec-principles_applied}

- **Store traffic breaks out locally.** Store traffic goes to cloud and SaaS through local breakout, inspected in the cloud, and no longer through the data centre; this is the first of the six network principles [@sn-handbook-10-3].
- **Every link is encrypted.** All WAN links are encrypted, private circuits and interconnects included [@sn-handbook-12-6].
- **Sites run what serves their operation.** Stores keep selling offline; the network design supports that, it does not replace it [@sn-handbook-11-5].
- **Policy is the retailer's.** The provider runs the platform; the retailer owns policy, addresses and the source of truth [@sn-handbook-14-2].

# Architecture Overview {#sec-architecture_overview}

| Element | Standard |
| :--- | :--- |
| Transport | Fibre or broadband (100-500 Mbit/s) plus 5G cellular backup; two fixed links in the 12 largest stores |
| Overlay | SD-WAN, co-managed: provider runs platform, retailer owns policy |
| Breakout | Local, through security service edge for web and SaaS; payment to processors by defined paths |
| Hubs | Colocation hubs, two metros by month 24, and SD-WAN gateways in two cloud regions |
| Resilience | Network equipment on UPS; offline card limits set per country; monthly failover tests |

: The store standard [@sn-handbook-11-6] {#tbl-standard}

```diagram
type: c4-container
id: fig-overview
title: "A store site on the new WAN and the hubs behind it"
alt: "In the store, the SD-WAN router carries traffic from the seven-segment site template over fibre and a 5G backup. Web and SaaS traffic breaks out locally through the security service edge of a second vendor. Other traffic goes through encrypted tunnels to the SD-WAN hubs in two colocation metros, which reach the primary cloud over interconnects and the partners through an exchange. The source of truth holds the intended state of every site and feeds the SD-WAN policy."
legend: auto
orientation: landscape
contrast: aa
boundaries:
  - {id: site, label: "Store (every site)", contains: [segments, router]}
  - {id: core, label: "Retailer network platform", contains: [hub, sot]}
elements:
  - {id: segments, kind: container, label: "Site segments", technology: "Seven-segment template", description: "Tills, terminals, store kit, staff", at: [0, 0]}
  - {id: router, kind: container, label: "SD-WAN router", technology: "Fibre plus 5G", description: "Best path per application", at: [0, 1]}
  - {id: hub, kind: container, label: "SD-WAN hubs", technology: "Two colocation metros", description: "Join stores, clouds, partners", at: [0, 2]}
  - {id: cloud, kind: system, external: true, label: "Primary cloud", description: "Transit hub per region", at: [0, 3]}
  - {id: sse, kind: system, external: true, label: "Security service edge", description: "Second vendor", at: [1, 1]}
  - {id: sot, kind: container, label: "Source of truth", technology: "Open source", description: "Intended state, addresses", at: [1, 2]}
  - {id: partners, kind: system, external: true, label: "Partners", description: "Exchange or APIs", at: [1, 3]}
relations:
  - {from: segments, to: router, label: "Site traffic", technology: "Segments"}
  - {from: router, to: hub, label: "Tunnels", technology: "Encrypted"}
  - {from: router, to: sse, label: "Breakout", technology: "Web, SaaS"}
  - {from: hub, to: cloud, label: "Interconnects", technology: "2 x 10 Gbit/s"}
  - {from: hub, to: partners, label: "Exchange", technology: "Private"}
  - {from: sot, to: hub, label: "Policy", technology: "Intended state"}
```


## The hubs {#sec-hubs}

| Role | Before | After (month 24) |
| :--- | :--- | :--- |
| Cloud interconnects | One 1 Gbit/s link from the data centre | Two 10 Gbit/s links from each of two colocation hubs, two provider locations |
| Second cloud | Internet tunnels | Exchange connection from the primary hub until the analytics move in 2027 |
| Store WAN hub | Data centre | SD-WAN hubs in both colocation sites and gateways in two cloud regions |
| Partners | 14 private links into the data centre | 9 through the exchange, 5 moved to APIs over the internet |
| Remote access | VPN in the data centre | Zero trust access for users; VPN for 40 administrators until month 28 |

: Hub roles before and after [@sn-handbook-12-6] {#tbl-hubs}

```diagram
type: deployment
id: fig-site-hubs
title: "A store, the two hubs and the primary cloud"
alt: "A store holds an SD-WAN router with a fibre line and a 5G backup. It reaches two colocation hubs in two metros, each with an SD-WAN hub and two 10 Gbit/s encrypted interconnects to the primary cloud, and the cloud regions host SD-WAN gateways."
nodes:
  - id: store
    label: Store
    technology: Seven-segment site template
    contains: [router]
  - id: hubs
    label: Colocation hubs
    technology: Two metros
    contains: [hub]
  - id: cloud
    label: Primary cloud
    technology: Two EU regions
    contains: [gw]
elements:
  - id: router
    kind: container
    label: SD-WAN router
    technology: Fibre plus 5G backup
    description: Steers each application over the best path
    at: [0, 0]
  - id: hub
    kind: container
    label: SD-WAN hub
    technology: Exchange and interconnects
    description: Joins stores, clouds and partners
    at: [0, 1]
  - id: gw
    kind: container
    label: SD-WAN gateways
    technology: Transit hub per region
    description: Stores reach cloud services
    at: [0, 2]
relations:
  - from: router
    to: hub
    label: Tunnels
    technology: Encrypted
  - from: hub
    to: gw
    label: 2 x 10 Gbit/s
    technology: Encrypted
  - from: router
    to: gw
    label: To gateways
    technology: Encrypted
```

Each of the retailer's 42 cloud accounts, and every account vended since, takes its network from its region's transit hub; traffic between production and non-production, and all internet egress, is inspected [@sn-handbook-12-3].

## Offline operation {#sec-offline}

Both paths can fail at once. Tills then sell offline within card limits that the payment team sets per country, and the router, switches and access points stay on battery for the two-hour offline design [@sn-handbook-11-6]. Monthly failover tests pull the fixed line in each store and check that card payments, the store kit and handhelds keep working over cellular [@sn-handbook-11-6].

# Architecture Building Blocks {#sec-architecture_building_blocks}

<!-- reference-abbs -->

# Solution Building Blocks {#sec-solution_building_blocks}

The products are chosen in the carrier tender of three lots: fixed access, cellular backup and managed SD-WAN [@sn-handbook-14-6].

<!-- reference-sbbs -->

## ABB Coverage {#sec-abb_coverage}

<!-- reference-coverage -->

# Key Decisions {#sec-key_decisions}

| Decision | Choice | Reason |
| :--- | :--- | :--- |
| Sourcing of network and security | SD-WAN from the provider's platform, security service edge from another vendor | Keep network and security sourcing separate [@sn-handbook-11-4] |
| Operation | Co-management | The retailer keeps policy, addresses and the source of truth [@sn-handbook-14-2] |
| Hub location | Existing colocation site and a second metro | One hub can fail; the data centre closes [@sn-handbook-12-6] |
| Payment path to the processor | Exchange connection, temporary encrypted tunnel while the processor provisions it | The processor confirmed its exchange link only in month 22 [@sn-handbook-12-6] |
| Rollout order | 40 acquired stores, then 60 stores for wave 3, then refurbishments, then the rest | Contract dates and the migration waves [@sn-handbook-11-6] |

: Key decisions {#tbl-decisions}

# Quality Attributes {#sec-quality_attributes}

| Attribute | Target | Result after rollout |
| :--- | :--- | :--- |
| Capacity per store | 100 to 500 Mbit/s | From 20 Mbit/s to 100-500 Mbit/s [@sn-handbook-11-6] |
| Latency to the collaboration suite | No detour through a data centre | About 40 ms lower [@sn-handbook-11-6] |
| Availability of card payments | Two paths and offline limits | Measured in 2028 |
| Cost | Store WAN about 2.9 million euros a year | From about 4.1 million [@sn-handbook-11-6] |
| Repair | Store links repaired within 8 hours | In the access contracts [@sn-handbook-14-6] |

: Quality attributes {#tbl-quality}

# Variations and Options {#sec-variations_and_options}

- **Largest stores.** The 12 largest stores have two fixed links as well as cellular [@sn-handbook-11-6].
- **Long fibre lead times.** Where fibre takes more than 90 days, as for 31 stores in two countries, cellular is the primary path for up to four months [@sn-handbook-14-6].
- **Weak indoor signal.** An external antenna, after a signal survey, about 600 euros per store [@sn-handbook-11-6].
- **Warehouses.** The same overlay; the largest warehouse's robots are covered by redesigned Wi-Fi, with private cellular kept as an option for its yard [@sn-handbook-14-4].

# Constraints {#sec-constraints}

- Each store changes once: acquired stores are readdressed during their WAN move [@sn-handbook-13-6].
- Payment paths are approved by the payment card compliance lead [@sn-handbook-11-6].
- The acquired stores' contracts end in 2026; the main contract at the end of 2027 [@sn-handbook-11-6].

# Conformance {#sec-conformance}

A site conforms when its devices match their intended state in the source of truth, it follows the seven-segment template, its signal survey is on file, and its last monthly failover test passed. In 2025, 38 stores, mostly acquired ones, did not follow the template [@sn-handbook-13-4] [@sn-handbook-13-5].

**What the first 40 stores changed (version 1.1).** The failover test showed that cellular routers in back rooms had too little signal in 9 of the first 40 stores; backup would have failed there. A signal survey joined the site checklist, with external antennas where it asks for them [@sn-handbook-11-6]. In the first readdressed store, payment terminals held their gateway by address, and the store sold on offline card limits for three hours; site devices are now configured by name [@sn-handbook-13-6].

# Governance {#sec-governance}

The network lead owns this architecture; the network architect owns the source of truth and the address plan; the design authority approves exceptions [@sn-handbook-10-4]. A monthly review ranks providers by store from SD-WAN telemetry [@sn-handbook-14-5].

**Results at version 1.2.** All 220 stores used the new WAN by the end of 2027, with no early exit fee [@sn-handbook-11-6]. The 40 acquired stores moved first, in 2026, then 60 stores early for wave 3, then refurbished stores, and the rest in the last four months of 2027 [@sn-handbook-11-6] [@sn-assumptions]. The second hub was live in month 24, and the remaining hub roles leave the data centre by month 28 [@sn-handbook-12-6].
