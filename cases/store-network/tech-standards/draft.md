# Technology Standards: Addressing, Naming and Site Design

*One address plan, names instead of addresses, and seven segments for every site*

2028-01-28
<a id="sec-purpose_scope"></a>

# Purpose and Scope

In 2025 the 40 acquired stores used the same 192.168.x range in every store, with translation at each router, and 19 of the first 31 cloud accounts used the provider's default range, which overlapped each other and two country store ranges [1] [2]. The new WAN and the transit hub need a unique address everywhere [2]. These standards cover addresses, names and site templates for every store, warehouse, office, hub and cloud account.

The rules are short. Nothing uses a range the plan has not allocated. Each store gets its own /22 during its WAN move, so it changes once. Cloud accounts receive their ranges through the landing zone. Devices reach services by name. Every site follows the seven-segment template, and the source of truth holds its intended state [3] [4] [2].

This document follows The TOGAF Standard, 10th Edition: Architecture Repository, Standards Information Base (The Open Group, 2022) and [TOGAF 9.1, chapter 41.4 Standards Information Base (The Open Group, 2011)](https://pubs.opengroup.org/architecture/togaf91-doc/m/chap41.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-lifecycle"></a>

# Standards Lifecycle

Entries move from trial to active, and from active to deprecated and obsolete. A deprecated entry is allowed only under a dated exception from the design authority; an obsolete one is not allowed [5].

<a id="tbl-standards-summary"></a>**Table 1.** Standards by domain and lifecycle stage

| Domain | Active | Obsolete |
| :--- | ---: | ---: |
| Technology | 14 | 3 |

<a id="sec-catalog"></a>

# Standards Catalogue

<a id="tbl-standards-technology"></a>**Table 2.** Technology standards

| Category | Standard | Class | Status | Next review |
| :--- | :--- | :--- | :--- | :--- |
| Addressing | **A unique /22 per store from the sites block** | Organizational | Standard (active) | 2029-01-31 |
| Addressing | **An acquisition block and a translation process for acquired companies** | Organizational | Standard (active) | 2029-01-31 |
| Addressing | **An address management tool as the record of allocations** | Organizational | Standard (active) | 2029-01-31 |
| Addressing | **Cloud networks allocated from the cloud block through the landing zone** | Organizational | Standard (active) | 2029-01-31 |
| Addressing | **Dual stack for public services; IPv6 inside new Kubernetes clusters RFC 8200** | Industry | Standard (active) | 2029-01-31 |
| Addressing | **One hierarchical address plan for sites** | Organizational | Standard (active) | 2029-01-31 |
| Addressing | **RFC 1918 private space for internal networks RFC 1918** | Industry | Standard (active) | 2029-01-31 |
| Addressing | **The provider's default range for cloud networks** | Organizational | Retired (obsolete) | — |
| Addressing | **The same 192.168.x range in every store with translation at the router** | Organizational | Retired (obsolete) | — |
| Naming | **Private DNS zones resolved the same way from stores** | Organizational | Standard (active) | 2029-01-31 |
| Naming | **Site devices and payment terminals reach services by DNS name** | Organizational | Standard (active) | 2029-01-31 |
| Naming | **Two registrars for all public domains** | Organizational | Standard (active) | 2029-01-31 |
| Naming | **Device configuration that holds a service address** | Organizational | Retired (obsolete) | — |
| Site design | **The seven-segment site template** | Organizational | Standard (active) | 2029-01-31 |
| Source of truth | **An open-source source of truth holds the intended state of every site and device** | Organizational | Standard (active) | 2029-01-31 |
| Transport | **Encryption on every WAN link** | Organizational | Standard (active) | 2029-01-31 |
| Transport | **Payment paths approved under PCI DSS PCI DSS 4.0.1** | Industry | Standard (active) | 2029-01-31 |

<a id="sec-plan"></a>

## The address plan

<a id="tbl-plan"></a>**Table 3.** The blocks of the address plan [1] [2]

| Block | Holds | Allocated by |
| :--- | :--- | :--- |
| Sites | A /22 per store, larger ranges per warehouse and office | Address tool, at the WAN move |
| Hubs | The two colocation hubs and their interconnects | Network architect |
| Clouds | Every account's networks, per region | Landing zone, automatically |
| Acquisitions | Acquired sites until they move into the plan | Network architect, with translation |

<a id="sec-results"></a>

## Results at the end of 2027

<a id="tbl-results"></a>**Table 4.** Findings, rules and results [3] [4] [2]

| Finding in 2025 | Rule | State at the end of 2027 |
| :--- | :--- | :--- |
| 40 acquired stores on one 192.168.x range | NET-03 | Each on its own /22, set during its WAN move |
| 19 of 31 cloud accounts on the default range | NET-05 | Every account from the cloud block, the first 42 included; 19 readdressed or rebuilt |
| Two country store ranges overlapping cloud | NET-01 | Cloud networks moved; store ranges kept |
| Allocation in spreadsheets | NET-07 | Address tool, automated through the landing zone |
| 38 stores off the site template | NET-14 | Store devices 98 % matching their intended state |

No internal ranges overlap, every network is allocated from the plan, and cloud accounts receive their ranges in minutes [2]. Cloud accounts with simple workloads were rebuilt from code in new ranges; four with complex databases were readdressed in place [2].

**What the first readdressed store added (version 1.1).** Payment terminals held the old address of the store payment gateway, and the store sold on offline card limits for three hours. NET-10 makes names the rule for site devices; the terminal vendor pushed the change to every terminal before further moves, which delayed the rollout by four weeks [2].

<a id="sec-transitions"></a>

# Phase-Out and Replacement

<a id="tbl-standards-transitions"></a>**Table 5.** Standards being phased out or retired

| Standard | Status | Replaced by | Rationale |
| :--- | :--- | :--- | :--- |
| **The same 192.168.x range in every store with translation at the router** | Retired (obsolete) | A unique /22 per store from the sites block | The 40 acquired stores in 2025; none left by the end of 2027 |
| **The provider's default range for cloud networks** | Retired (obsolete) | Cloud networks allocated from the cloud block through the landing zone | 19 of the first 31 accounts in 2025, overlapping each other and two country store ranges; rebuilt or readdressed |
| **Device configuration that holds a service address** | Retired (obsolete) | Site devices and payment terminals reach services by DNS name | Payment terminals held the store payment gateway by address; the first readdressed store sold on offline limits for three hours |

The obsolete entries left with the WAN rollout: each acquired store left the shared 192.168.x range on the day it moved, and the translation at its router went with the old circuit [2]. The acquisition block and its translation process stay active for future acquisitions [2].

<a id="sec-governance"></a>

# Governance and Review

The network lead owns these standards and the network architect owns the address plan and the source of truth; the design authority approves exceptions [6]. Discovery compares the network with its recorded intent, and a device that drifts from it is a finding for the site's owner [4].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 13.1: IP Address Planning and Management*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch13-addressing-naming-and-network-standards.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 13.6: Worked Example — Untangling Overlapping Addresses after the Acquisition*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch13-addressing-naming-and-network-standards.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 13.4: Network Standards and Reference Designs*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch13-addressing-naming-and-network-standards.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 13.5: Source of Truth for the Network*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch13-addressing-naming-and-network-standards.qmd
5. DocForge enterprise cloud strategy examples (2026). *A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap: illustrative assumptions (cases/store-network/assumptions.yaml)*.
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 10.4: Network Architecture Governance*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch10-enterprise-network-strategy.qmd
