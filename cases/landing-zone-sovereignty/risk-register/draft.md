# Risk Register: Sovereignty and Provider Dependence

*What the board asked, what the controls reduce and what the board accepted knowingly*

2027-01-28
<a id="sec-context_and_scope"></a>

# Context and Scope

In March 2026, after press reports on foreign access to cloud data, the board asked: "Is our data safe from foreign governments, and could a foreign decision stop our business?" [1] [2]. The chief architect, the data protection officer and the general counsel ran the assessment in six weeks. They split the question in two: who can reach the data, and what keeps the business running [1].

This register holds the risks behind that answer for the 150 workloads, about 75 % of them heading to one hyperscaler [3] [1]. The workloads hold mostly customer, order, stock and supplier data; there is no classified data and no defence customer [4]. The retailer is an important entity under NIS2 as the operator of an online marketplace, and its auditors use DORA practices as a reference [5].

This document follows [ISO 31000:2018](https://www.iso.org/standard/65694.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-risk_criteria"></a>

# Risk Criteria

Likelihood and impact are scored from 1 to 5. Impact 5 means a stop of important services for days or the loss of a licence to trade; impact 4 means exposure of customer or staff data. A score of 12 or more goes to the executive committee each quarter; any risk with impact 5 goes to the board each year with the strategy, whatever its likelihood [2].

<a id="tbl-levels"></a>**Table 1.** Sovereignty levels of the 150 workloads [4] [6] [1]

| Level | Workloads | Controls |
| :--- | ---: | :--- |
| 0: EU regions, standard terms | 128 | EU regions; contract terms on transfers and notification |
| 1: customer-controlled keys | 19 | Customer-managed keys; for the five most sensitive, an external key manager held by the retailer |
| 2: EU-resident operations | 3 | Certified national hosting for pharmacy data |
| 3: EU-controlled provider | 0 | None needed |

<a id="sec-register_summary"></a>

# Register Summary

<a id="tbl-risk-summary-kind"></a>**Table 2.** Items per kind

| Kind | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| Risk | 0 | 6 | 1 | 7 |
| Assumption | 2 | 0 | 0 | 2 |
| Issue | 0 | 0 | 1 | 1 |
| Dependency | 0 | 1 | 0 | 1 |
| Technical debt | 0 | 0 | 0 | 0 |
| **Total** | **2** | **7** | **2** | **11** |

<a id="tbl-risk-summary-band"></a>**Table 3.** Items per band

| Band | Open | In progress | Closed | Total |
| :--- | ---: | ---: | ---: | ---: |
| High | 0 | 0 | 0 | 0 |
| Medium | 0 | 5 | 0 | 5 |
| Low | 0 | 1 | 1 | 2 |
| Not scored | 0 | 0 | 0 | 0 |
| **Total** | **0** | **6** | **1** | **7** |

Two risks have impact 5 and the lowest likelihood: R-02 and R-03. R-03 is closed because the three pharmacy workloads run in certified national hosting. R-02 is the risk the board accepted: the parent company's legal reach does not go away, so the controls aim at continuity rather than at removing it [1].

<a id="tbl-risk-matrix"></a>**Table 4.** Likelihood × impact matrix

| Likelihood \ Impact | 1 | 2 | 3 | 4 | 5 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 5 | — | — | — | — | — |
| 4 | — | — | — | — | — |
| 3 | — | — | R-04, R-06, R-07 | — | — |
| 2 | — | — | — | R-01, R-05 | — |
| 1 | — | — | — | — | R-02, R-03 |

<a id="sec-risks"></a>

# Risks

<a id="tbl-risk-register"></a>**Table 5.** Risks and technical debt by score

| ID | Title | Score | Band |
| :--- | :--- | ---: | :--- |
| R-04 | Leaving costs too much to be credible | 9 | Medium |
| R-06 | The answer goes stale | 9 | Medium |
| R-07 | Supervisor finds provider dependence unmanaged | 9 | Medium |
| R-01 | Foreign order compels access to data | 8 | Medium |
| R-05 | External key manager unavailable | 8 | Medium |
| R-02 | Foreign decision stops the primary cloud | 5 | Low |
| R-03 | Health data outside certified hosting | 5 | Low |

<a id="tbl-risk-treatment"></a>**Table 6.** Treatment, ownership and status

| ID | Treatment | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| R-04 | Reduce | Chief architect | 2027-12-31 | In progress |
| R-06 | Reduce | Chief architect | 2028-01-31 | In progress |
| R-07 | Reduce | Deputy chief information security officer | 2027-12-31 | In progress |
| R-01 | Reduce | General counsel | 2027-12-31 | In progress |
| R-05 | Reduce | Deputy chief information security officer | 2027-06-30 | In progress |
| R-02 | Reduce | Head of cloud platform | 2027-12-31 | In progress |
| R-03 | Avoid | Pharmacy concessions lead | 2026-12-31 | Closed |

<a id="sec-issues"></a>

# Issues

<a id="tbl-raid-assumptions"></a>**Table 7.** Recorded assumptions

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| A-01 | EU regions hold every copy | Data protection officer | 2027-06-30 | Open |
| A-02 | A foreign stop gives time to react | Head of cloud platform | 2027-12-31 | Open |

<a id="tbl-raid-issues"></a>**Table 8.** Recorded issues

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| I-01 | First key design used keys the provider operates | Deputy chief information security officer | 2026-11-30 | Closed |

<a id="tbl-raid-dependencies"></a>**Table 9.** Recorded dependencies

| ID | Title | Owner | Due | Status |
| :--- | :--- | :--- | :--- | :--- |
| D-01 | Provider services call out to the external key manager | Cloud foundation lead | 2027-06-30 | In progress |

**I-01, the first key design.** Customer-managed keys in the provider's key service protect data from other tenants and from careless access. Counsel noted that the provider could still be compelled to use keys it operated. For the five most sensitive workloads the design moved to an external key manager held by the retailer; the provider's services call out to it [1]. The decision record of 6 May 2026 holds the options.

<a id="sec-treatment_plan"></a>

# Treatment Plan

<a id="tbl-treatment"></a>**Table 10.** Treatment plan [6] [1] [7]

| Item | Action | Owner | Due |
| :--- | :--- | :--- | :--- |
| R-01 | Customer-managed keys for the 19 level 1 workloads; external key manager for the five most sensitive; notification commitments in the contract | Deputy chief information security officer | Done in 2026 |
| R-02, A-02 | Exit plans for the important services and a yearly restore test in an alternative environment | Head of cloud platform | First tests in 2027 |
| R-04 | Portable formats for order, stock and payment data; switching rights of the Data Act in the exit plans | Chief architect | 31 December 2027 |
| R-05, D-01 | Key manager in two sites; runbook tested every quarter; services without external key support excluded for these workloads | Deputy chief information security officer | 30 June 2027 |
| R-06 | Levels kept in the inventory; review each January with the strategy, and on new laws, offerings or customers | Chief architect | Each January |
| R-07 | Register of tier 1 providers and exit plans, with DORA practices as the reference | Deputy chief information security officer | 31 December 2027 |

The board rejected moving everything to the provider's sovereign partition. Its catalogue lacked two managed services the order platform uses, and it would have cost about 15 % more [8] [1]. It would also have left the technology in one supplier's hands, which exit plans and portable formats address better [4].

<a id="sec-monitoring_and_review"></a>

# Monitoring and Review

The assessment is an appendix of the infrastructure strategy and is reviewed each January with it [1]. This first review, in January 2027, closed R-03 and I-01. It lowered the likelihood of R-04 from 4 to 3: switching charges are prohibited from 12 January 2027 under the Data Act, which leaves cost and effort, not fees, as the barrier [5] [2]. It added R-07 after guidance from the NIS2 supervisor on provider dependence [7] [2]. Customers who ask similar questions receive a summary of the two-page answer [1]. The executive committee next sees the register on 30 April 2027; the next yearly review is due in January 2028.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 17.6: Worked Example — Answering the Board's Sovereignty Question*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch17-sovereignty-regulation-and-data-residency.qmd
2. DocForge enterprise cloud strategy examples (2026). *A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty: illustrative assumptions (cases/landing-zone-sovereignty/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 3.6: Worked Example — Choosing the Primary Provider Again after Five Years*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch03-sourcing-models-and-provider-selection.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 17.1: Sovereignty: Data, Operations and Technology*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch17-sovereignty-regulation-and-data-residency.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 17.2: European Rules: Data Act, NIS2 and DORA*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch17-sovereignty-regulation-and-data-residency.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 17.5: Assessing a Sovereignty Requirement*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch17-sovereignty-regulation-and-data-residency.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.6: Worked Example — An Exit Plan the Auditors Accepted*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 17.4: Sovereign Offerings and Their Limits*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch17-sovereignty-regulation-and-data-residency.qmd
