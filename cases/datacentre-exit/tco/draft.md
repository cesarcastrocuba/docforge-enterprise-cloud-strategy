# Total Cost of Ownership: Leaving the Virtualization Contract

*Four ways to pay for 1,120 virtual machines that will mostly be gone in thirty months*

2026-07-31
<a id="sec-executive_summary"></a>

# Executive Summary

The virtualization vendor's renewal offer raises Quillmere Retail Group's cost about 2.7 times, to about 1.9 million euros a year, with a three-year minimum term [1]. Renewing as offered would cost about 5.7 million euros in licences over three years, for an estate that shrinks with every migration wave. The data centre closes in month 30, June 2028, and fewer than 60 workloads will stay on premises after 2028 [2] [3].

The recommendation is to cut the data centre hosts to the minimum and renew them for one year only, at about **1.2 million euros**, and to move the colocation estate to a hyperconverged cluster with another hypervisor in 2026. The hall plan keeps data centre hosts running until month 29. Those still needed after July 2027 are renewed in short steps, for about 0.18 million euros more. Licences over three years come to about **1.8 million euros** instead of 5.7 [1] [4].

It is not the cheapest total. Moving the colocation estate now without any renewal would cost about 0.7 million euros less on paper, but with no licence after July 2026 every data centre machine still in the building then must be converted too: most of the 980, which leave within thirty months anyway, in the middle of waves 2 and 3 [1] [4].

This document follows [FinOps Framework cost categories](https://www.finops.org/framework/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-scope_and_assumptions"></a>

# Scope and Assumptions

<a id="tbl-scope"></a>**Table 1.** Scope and assumptions

| Item | Value |
| :--- | :--- |
| Estate | 980 virtual machines on 46 hosts in the primary data centre; 140 in colocation; all on the leading platform [5] |
| Renewal offer | About 2.7 times the current cost, about 1.9 million euros a year, three-year minimum [1] |
| Current term | Ends 31 July 2026 [4] |
| Data centre | Closed in month 30, June 2028; workloads leave through waves 2 to 4 [2] |
| After 2028 | Fewer than 60 workloads on premises, mostly warehouse systems in colocation; the ERP there is retired in 2028 [3] [4] |
| Other hypervisor | Licensed by a three-year subscription per band of hosts: 200,000 euros a year for a band covering both estates, 46 + 6 hosts; 150,000 euros a year for the colocation band of up to eight hosts; the subscription starts with the first licence year in August 2026, and the move in July falls under the vendor's evaluation term [4] |
| Short renewals | Data centre hosts still needed after July 2027: about 60 host-months to May 2028, from 12 hosts down to 2, at the year-1 price of about 3,000 euros per host-month [4] |
| Colocation storage | Three-tier storage arrays at end of support in 2026; a scenario that keeps them for another year pays extended support [6] [4] |
| Horizon | Three licence years, August 2026 to July 2029 [4] |

Hardware, migration effort and the price of the other hypervisor are estimates of the infrastructure team [4]. Staff who run the platform are the same in every scenario and are left out.

<a id="sec-cost_model"></a>

# Cost Model

Costs fall in three categories: licences of the current platform and of the other hypervisor; hardware, a six-node hyperconverged cluster in colocation or the refresh of the old storage arrays; and migration, the conversion of virtual machines and their backup tooling. The table below comes from `data/costs.csv`.

<a id="tbl-tco-comparison"></a>**Table 2.** Scenario comparison

| Scenario | Total cost |
| :--- | ---: |
| Renew for three years | €6,300,000.00 |
| Renew one year, then move the remainder | €3,230,000.00 |
| Move colocation estate now, data centre by exit | €1,820,000.00 |
| One-year renewal for data centre hosts; colocation moved now | €2,550,000.00 |

<a id="tbl-tco-1"></a>**Table 3.** Renew for three years — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €600,000.00 | €1,900,000.00 | €2,500,000.00 | €2,500,000.00 |
| 2 | €0.00 | €1,900,000.00 | €1,900,000.00 | €4,400,000.00 |
| 3 | €0.00 | €1,900,000.00 | €1,900,000.00 | €6,300,000.00 |
| **Total** | **€600,000.00** | **€5,700,000.00** | **€6,300,000.00** | **€6,300,000.00** |

<a id="tbl-tco-2"></a>**Table 4.** Renew one year, then move the remainder — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €0.00 | €1,980,000.00 | €1,980,000.00 | €1,980,000.00 |
| 2 | €520,000.00 | €580,000.00 | €1,100,000.00 | €3,080,000.00 |
| 3 | €0.00 | €150,000.00 | €150,000.00 | €3,230,000.00 |
| **Total** | **€520,000.00** | **€2,710,000.00** | **€3,230,000.00** | **€3,230,000.00** |

<a id="tbl-tco-3"></a>**Table 5.** Move colocation estate now, data centre by exit — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €520,000.00 | €900,000.00 | €1,420,000.00 | €1,420,000.00 |
| 2 | €0.00 | €200,000.00 | €200,000.00 | €1,620,000.00 |
| 3 | €0.00 | €200,000.00 | €200,000.00 | €1,820,000.00 |
| **Total** | **€520,000.00** | **€1,300,000.00** | **€1,820,000.00** | **€1,820,000.00** |

<a id="tbl-tco-4"></a>**Table 6.** One-year renewal for data centre hosts; colocation moved now — annual cost profile

| Year | CAPEX | OPEX | Total | Cumulative |
| ---: | ---: | ---: | ---: | ---: |
| 1 | €520,000.00 | €1,550,000.00 | €2,070,000.00 | €2,070,000.00 |
| 2 | €0.00 | €330,000.00 | €330,000.00 | €2,400,000.00 |
| 3 | €0.00 | €150,000.00 | €150,000.00 | €2,550,000.00 |
| **Total** | **€520,000.00** | **€2,030,000.00** | **€2,550,000.00** | **€2,550,000.00** |

<a id="sec-scenarios_compared"></a>

# Scenarios Compared

<a id="tbl-scenarios"></a>**Table 7.** Scenarios [1] [4]

| Scenario | Licences over three years | Migration effort | Risk |
| :--- | :--- | :--- | :--- |
| Renew for three years | About 5.7 million euros | None | Paying for a shrinking estate |
| Renew one year, then move the remainder | About 1.9 + 0.3 + 0.18 million euros | Moderate, in 2027 | Tight timing: the move falls in wave 4 |
| Move colocation estate now, data centre by exit | About 0.6 million euros | High, in 2026 | Tool replacement under pressure; data centre machines still in place in July 2026 converted before they leave |
| One-year renewal for data centre hosts; colocation moved now | About 1.2 + 0.18 + 0.45 million euros | Moderate, in 2026, 140 machines | Hosts cut to the minimum must carry the data centre for a year; short renewals priced by the vendor |

The fourth scenario was not in the vendor's offer. It came from cutting the data centre hosts to the minimum the waves needed and asking for a one-year term on those hosts only [1].

<a id="sec-benefits_and_roi"></a>

# Benefits and ROI

Against the renewal as offered, the recommended scenario saves about 3.75 million euros in total cost over three years (6.3 against 2.55 million), about 3.9 million of it in licences. It also replaces the colocation storage arrays, which reached end of support, with a cluster sized for what stays [6]. Once the last data centre host stops in month 29, the retailer runs one hypervisor on premises instead of three. Kubernetes runs in the cloud and at the edge [7]. The two smaller hypervisors, one on the store servers of the acquired chain, hold no machine in this model; they leave with the waves and the store kit [4].

No private cloud is built. Fewer than 60 workloads stay on premises, and simple virtualization with automation serves them [3].

<a id="sec-sensitivity_and_risks"></a>

# Sensitivity and Risks

- **The hall plan outlasts the renewal.** By plan, hall B empties in month 24 and hall A in month 30. Many data centre machines are still in the building when the one-year renewal ends in July 2027. Their hosts are renewed in short steps, about 60 host-months to May 2028. If the waves slip, the steps last longer [2] [4].
- **Supporting tools.** Backup, monitoring and security agents must support the new hypervisor before any machine moves; a gap there would leave machines without application-consistent backups.
- **The vendor refuses a one-year term or short renewals.** The fallback is the second scenario, about 0.7 million euros more, counting the same licences for the data centre hosts still needed after July 2027.
- **No renewal at all.** It saves about 0.7 million euros on paper and spends it in risk: conversions of most of the 980 data centre machines during waves 2 and 3, by the same engineers, for machines that leave within thirty months.

<a id="sec-recommendation"></a>

# Recommendation

Cut the data centre hosts to the minimum the waves need and renew them for one year at about 1.2 million euros. Move the 140 colocation machines to a six-node hyperconverged cluster with another hypervisor, planned for April 2026, month 4 [1] [4]. Let data centre workloads leave through the waves, and renew the hosts still needed after July 2027 in short steps until the last one stops.

<a id="sec-annexes"></a>

# Annexes

<a id="sec-move"></a>

## The colocation move, April to July 2026

The first move of the colocation estate was planned for month 4, April 2026. A test found that the backup tool did not support the new hypervisor's snapshots. Moving would have left 140 virtual machines without application-consistent backups [1].

The team paused, replaced the backup tool in two months and moved in month 7, July 2026, inside the current term that ended on 31 July [1] [4]. The replacement tool cost about 90,000 euros, not in the model above [4].

The pause showed that tool replacement, not image conversion, sets the pace of a hypervisor move [1]. The checklist for any later move to the cluster starts with backup, monitoring and security agents.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 7.6: Worked Example — Leaving a Virtualization Contract*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch07-private-and-hybrid-cloud.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 6.6: Worked Example — Closing the Primary Data Centre*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch06-data-centre-strategy.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 7.2: Private Cloud Platforms*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch07-private-and-hybrid-cloud.qmd
4. DocForge enterprise cloud strategy examples (2026). *Closing the primary data centre and leaving a virtualization contract: illustrative assumptions (cases/datacentre-exit/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 7.1: Virtualization after the Market Changes*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch07-private-and-hybrid-cloud.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 7.3: Hyperconverged and Converged Infrastructure*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch07-private-and-hybrid-cloud.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 7.5: Operating One Estate across Places*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch07-private-and-hybrid-cloud.qmd
