---
title: "Technology Standards: Addressing, Naming and Site Design"
doc_type: "tech-standards"
subtitle: "One address plan, names instead of addresses, and seven segments for every site"
scope: "Addresses, names and site templates of the 220 stores, the 4 warehouses, the offices, the hubs and every cloud account of Quillmere Retail Group"
version: "1.2.0"
status: "Approved"
owner: "Network lead"
review_date: "2029-01-31"
language: "en"
date: "2028-01-28"
data:
  standards: "data/standards.yaml"
document_control:
  version: "1.2.0"
  status: "Approved"
  owner: "Network lead"
  reviewers:
    - "Network architect"
    - "Cloud platform team"
    - "Store technology lead"
    - "Payment card compliance lead"
  approvers:
    - "Design authority"
  history:
    - version: "1.0.0"
      date: "2026-03-31"
      author: "Network lead"
      changes: "Address plan, the unique /22 per store, cloud ranges through the landing zone, DNS, registrars and the site template"
    - version: "1.1.0"
      date: "2026-12-18"
      author: "Network lead"
      changes: "NET-10 and NET-11 after the first readdressed store: site devices and payment terminals reach services by name"
    - version: "1.2.0"
      date: "2028-01-28"
      author: "Network lead"
      changes: "Results at the end of 2027; NET-04 and NET-06 obsolete; IPv6 in clusters active"
---

# Purpose and Scope {#sec-purpose_scope}

In 2025 the 40 acquired stores used the same 192.168.x range in every store, with translation at each router, and 19 of the first 31 cloud accounts used the provider's default range, which overlapped each other and two country store ranges [@sn-handbook-13-1] [@sn-handbook-13-6]. The new WAN and the transit hub need a unique address everywhere [@sn-handbook-13-6]. These standards cover addresses, names and site templates for every store, warehouse, office, hub and cloud account.

The rules are short. Nothing uses a range the plan has not allocated. Each store gets its own /22 during its WAN move, so it changes once. Cloud accounts receive their ranges through the landing zone. Devices reach services by name. Every site follows the seven-segment template, and the source of truth holds its intended state [@sn-handbook-13-4] [@sn-handbook-13-5] [@sn-handbook-13-6].

<!-- standards -->

# Standards Lifecycle {#sec-lifecycle}

Entries move from trial to active, and from active to deprecated and obsolete. A deprecated entry is allowed only under a dated exception from the design authority; an obsolete one is not allowed [@sn-assumptions].

<!-- standards-summary -->

# Standards Catalogue {#sec-catalog}

<!-- standards-catalog -->

## The address plan {#sec-plan}

| Block | Holds | Allocated by |
| :--- | :--- | :--- |
| Sites | A /22 per store, larger ranges per warehouse and office | Address tool, at the WAN move |
| Hubs | The two colocation hubs and their interconnects | Network architect |
| Clouds | Every account's networks, per region | Landing zone, automatically |
| Acquisitions | Acquired sites until they move into the plan | Network architect, with translation |

: The blocks of the address plan [@sn-handbook-13-1] [@sn-handbook-13-6] {#tbl-plan}

## Results at the end of 2027 {#sec-results}

| Finding in 2025 | Rule | State at the end of 2027 |
| :--- | :--- | :--- |
| 40 acquired stores on one 192.168.x range | NET-03 | Each on its own /22, set during its WAN move |
| 19 of 31 cloud accounts on the default range | NET-05 | Every account from the cloud block, the first 42 included; 19 readdressed or rebuilt |
| Two country store ranges overlapping cloud | NET-01 | Cloud networks moved; store ranges kept |
| Allocation in spreadsheets | NET-07 | Address tool, automated through the landing zone |
| 38 stores off the site template | NET-14 | Store devices 98 % matching their intended state |

: Findings, rules and results [@sn-handbook-13-4] [@sn-handbook-13-5] [@sn-handbook-13-6] {#tbl-results}

No internal ranges overlap, every network is allocated from the plan, and cloud accounts receive their ranges in minutes [@sn-handbook-13-6]. Cloud accounts with simple workloads were rebuilt from code in new ranges; four with complex databases were readdressed in place [@sn-handbook-13-6].

**What the first readdressed store added (version 1.1).** Payment terminals held the old address of the store payment gateway, and the store sold on offline card limits for three hours. NET-10 makes names the rule for site devices; the terminal vendor pushed the change to every terminal before further moves, which delayed the rollout by four weeks [@sn-handbook-13-6].

# Phase-Out and Replacement {#sec-transitions}

<!-- standards-transitions -->

The obsolete entries left with the WAN rollout: each acquired store left the shared 192.168.x range on the day it moved, and the translation at its router went with the old circuit [@sn-handbook-13-6]. The acquisition block and its translation process stay active for future acquisitions [@sn-handbook-13-6].

# Governance and Review {#sec-governance}

The network lead owns these standards and the network architect owns the address plan and the source of truth; the design authority approves exceptions [@sn-handbook-10-4]. Discovery compares the network with its recorded intent, and a device that drifts from it is a finding for the site's owner [@sn-handbook-13-5].
