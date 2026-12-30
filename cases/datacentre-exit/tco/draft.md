---
title: "Total Cost of Ownership: Leaving the Virtualization Contract"
subtitle: "Four ways to pay for 1,120 virtual machines that will mostly be gone in thirty months"
doc_type: tco
currency: EUR
horizon_years: 3
scenarios:
  - "Renew for three years"
  - "Renew one year, then move the remainder"
  - "Move colocation estate now, data centre by exit"
  - "One-year renewal for data centre hosts; colocation moved now"
language: en
date: "2026-07-31"
data:
  costs: "data/costs.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of infrastructure"
  reviewers:
    - "Chief architect"
    - "Software asset manager"
    - "Migration programme lead"
    - "Finance partner"
  approvers:
    - "CIO"
  history:
    - version: "1.0.0"
      date: "2025-12-16"
      author: "Head of infrastructure"
      changes: "Four scenarios over three years; recommendation of the one-year renewal for data centre hosts, short renewals for the hosts still needed until month 29, and the colocation move in 2026"
    - version: "1.1.0"
      date: "2026-07-31"
      author: "Head of infrastructure"
      changes: "Annex on the colocation move: planned for April, done in July after the backup tool was replaced. Sections 1 to 7 stay as approved in December"
---

# Executive Summary {#sec-executive_summary}

The virtualization vendor's renewal offer raises Quillmere Retail Group's cost about 2.7 times, to about 1.9 million euros a year, with a three-year minimum term [@dcx-handbook-7-6]. Renewing as offered would cost about 5.7 million euros in licences over three years, for an estate that shrinks with every migration wave. The data centre closes in month 30, June 2028, and fewer than 60 workloads will stay on premises after 2028 [@dcx-handbook-6-6] [@dcx-handbook-7-2].

The recommendation is to cut the data centre hosts to the minimum and renew them for one year only, at about **1.2 million euros**, and to move the colocation estate to a hyperconverged cluster with another hypervisor in 2026. The hall plan keeps data centre hosts running until month 29. Those still needed after July 2027 are renewed in short steps, for about 0.18 million euros more. Licences over three years come to about **1.8 million euros** instead of 5.7 [@dcx-handbook-7-6] [@dcx-assumptions].

It is not the cheapest total. Moving the colocation estate now without any renewal would cost about 0.7 million euros less on paper, but with no licence after July 2026 every data centre machine still in the building then must be converted too: most of the 980, which leave within thirty months anyway, in the middle of waves 2 and 3 [@dcx-handbook-7-6] [@dcx-assumptions].

<!-- standards -->

# Scope and Assumptions {#sec-scope_and_assumptions}

| Item | Value |
| :--- | :--- |
| Estate | 980 virtual machines on 46 hosts in the primary data centre; 140 in colocation; all on the leading platform [@dcx-handbook-7-1] |
| Renewal offer | About 2.7 times the current cost, about 1.9 million euros a year, three-year minimum [@dcx-handbook-7-6] |
| Current term | Ends 31 July 2026 [@dcx-assumptions] |
| Data centre | Closed in month 30, June 2028; workloads leave through waves 2 to 4 [@dcx-handbook-6-6] |
| After 2028 | Fewer than 60 workloads on premises, mostly warehouse systems in colocation; the ERP there is retired in 2028 [@dcx-handbook-7-2] [@dcx-assumptions] |
| Other hypervisor | Licensed by a three-year subscription per band of hosts: 200,000 euros a year for a band covering both estates, 46 + 6 hosts; 150,000 euros a year for the colocation band of up to eight hosts; the subscription starts with the first licence year in August 2026, and the move in July falls under the vendor's evaluation term [@dcx-assumptions] |
| Short renewals | Data centre hosts still needed after July 2027: about 60 host-months to May 2028, from 12 hosts down to 2, at the year-1 price of about 3,000 euros per host-month [@dcx-assumptions] |
| Colocation storage | Three-tier storage arrays at end of support in 2026; a scenario that keeps them for another year pays extended support [@dcx-handbook-7-3] [@dcx-assumptions] |
| Horizon | Three licence years, August 2026 to July 2029 [@dcx-assumptions] |

: Scope and assumptions {#tbl-scope}

Hardware, migration effort and the price of the other hypervisor are estimates of the infrastructure team [@dcx-assumptions]. Staff who run the platform are the same in every scenario and are left out.

# Cost Model {#sec-cost_model}

Costs fall in three categories: licences of the current platform and of the other hypervisor; hardware, a six-node hyperconverged cluster in colocation or the refresh of the old storage arrays; and migration, the conversion of virtual machines and their backup tooling. The table below comes from `data/costs.csv`.

<!-- tco-summary -->

# Scenarios Compared {#sec-scenarios_compared}

| Scenario | Licences over three years | Migration effort | Risk |
| :--- | :--- | :--- | :--- |
| Renew for three years | About 5.7 million euros | None | Paying for a shrinking estate |
| Renew one year, then move the remainder | About 1.9 + 0.3 + 0.18 million euros | Moderate, in 2027 | Tight timing: the move falls in wave 4 |
| Move colocation estate now, data centre by exit | About 0.6 million euros | High, in 2026 | Tool replacement under pressure; data centre machines still in place in July 2026 converted before they leave |
| One-year renewal for data centre hosts; colocation moved now | About 1.2 + 0.18 + 0.45 million euros | Moderate, in 2026, 140 machines | Hosts cut to the minimum must carry the data centre for a year; short renewals priced by the vendor |

: Scenarios [@dcx-handbook-7-6] [@dcx-assumptions] {#tbl-scenarios}

The fourth scenario was not in the vendor's offer. It came from cutting the data centre hosts to the minimum the waves needed and asking for a one-year term on those hosts only [@dcx-handbook-7-6].

# Benefits and ROI {#sec-benefits_and_roi}

Against the renewal as offered, the recommended scenario saves about 3.75 million euros in total cost over three years (6.3 against 2.55 million), about 3.9 million of it in licences. It also replaces the colocation storage arrays, which reached end of support, with a cluster sized for what stays [@dcx-handbook-7-3]. Once the last data centre host stops in month 29, the retailer runs one hypervisor on premises instead of three. Kubernetes runs in the cloud and at the edge [@dcx-handbook-7-5]. The two smaller hypervisors, one on the store servers of the acquired chain, hold no machine in this model; they leave with the waves and the store kit [@dcx-assumptions].

No private cloud is built. Fewer than 60 workloads stay on premises, and simple virtualization with automation serves them [@dcx-handbook-7-2].

# Sensitivity and Risks {#sec-sensitivity_and_risks}

- **The hall plan outlasts the renewal.** By plan, hall B empties in month 24 and hall A in month 30. Many data centre machines are still in the building when the one-year renewal ends in July 2027. Their hosts are renewed in short steps, about 60 host-months to May 2028. If the waves slip, the steps last longer [@dcx-handbook-6-6] [@dcx-assumptions].
- **Supporting tools.** Backup, monitoring and security agents must support the new hypervisor before any machine moves; a gap there would leave machines without application-consistent backups.
- **The vendor refuses a one-year term or short renewals.** The fallback is the second scenario, about 0.7 million euros more, counting the same licences for the data centre hosts still needed after July 2027.
- **No renewal at all.** It saves about 0.7 million euros on paper and spends it in risk: conversions of most of the 980 data centre machines during waves 2 and 3, by the same engineers, for machines that leave within thirty months.

# Recommendation {#sec-recommendation}

Cut the data centre hosts to the minimum the waves need and renew them for one year at about 1.2 million euros. Move the 140 colocation machines to a six-node hyperconverged cluster with another hypervisor, planned for April 2026, month 4 [@dcx-handbook-7-6] [@dcx-assumptions]. Let data centre workloads leave through the waves, and renew the hosts still needed after July 2027 in short steps until the last one stops.

# Annexes {#sec-annexes}

## The colocation move, April to July 2026 {#sec-move}

The first move of the colocation estate was planned for month 4, April 2026. A test found that the backup tool did not support the new hypervisor's snapshots. Moving would have left 140 virtual machines without application-consistent backups [@dcx-handbook-7-6].

The team paused, replaced the backup tool in two months and moved in month 7, July 2026, inside the current term that ended on 31 July [@dcx-handbook-7-6] [@dcx-assumptions]. The replacement tool cost about 90,000 euros, not in the model above [@dcx-assumptions].

The pause showed that tool replacement, not image conversion, sets the pace of a hypervisor move [@dcx-handbook-7-6]. The checklist for any later move to the cluster starts with backup, monitoring and security agents.
