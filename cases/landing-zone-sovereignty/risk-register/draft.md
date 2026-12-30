---
title: "Risk Register: Sovereignty and Provider Dependence"
subtitle: "What the board asked, what the controls reduce and what the board accepted knowingly"
doc_type: "risk-register"
initiative: "Sovereignty assessment and cloud foundation"
version: "1.1.0"
status: "active"
owner: "Chief architect"
review_date: "2027-04-30"
scale: 5
language: "en"
date: "2027-01-28"
data:
  items: "data/items.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Data protection officer"
    - "General counsel"
    - "Deputy chief information security officer"
    - "Head of cloud platform"
  approvers:
    - "Board"
  history:
    - version: "1.0.0"
      date: "2026-06-02"
      author: "Chief architect"
      changes: "Register behind the two-page answer to the board; residual legal exposure accepted with controls and a yearly review"
    - version: "1.1.0"
      date: "2027-01-28"
      author: "Chief architect"
      changes: "First yearly review with the infrastructure strategy: R-03 and I-01 closed; R-04 rescored after the Data Act's ban on switching charges; R-07 added after the supervisor's guidance"
---

# Context and Scope {#sec-context_and_scope}

In March 2026, after press reports on foreign access to cloud data, the board asked: "Is our data safe from foreign governments, and could a foreign decision stop our business?" [@lzs-handbook-17-6] [@lzs-assumptions]. The chief architect, the data protection officer and the general counsel ran the assessment in six weeks. They split the question in two: who can reach the data, and what keeps the business running [@lzs-handbook-17-6].

This register holds the risks behind that answer for the 150 workloads, about 75 % of them heading to one hyperscaler [@lzs-handbook-3-6] [@lzs-handbook-17-6]. The workloads hold mostly customer, order, stock and supplier data; there is no classified data and no defence customer [@lzs-handbook-17-1]. The retailer is an important entity under NIS2 as the operator of an online marketplace, and its auditors use DORA practices as a reference [@lzs-handbook-17-2].

<!-- standards -->

# Risk Criteria {#sec-risk_criteria}

Likelihood and impact are scored from 1 to 5. Impact 5 means a stop of important services for days or the loss of a licence to trade; impact 4 means exposure of customer or staff data. A score of 12 or more goes to the executive committee each quarter; any risk with impact 5 goes to the board each year with the strategy, whatever its likelihood [@lzs-assumptions].

| Level | Workloads | Controls |
| :--- | ---: | :--- |
| 0: EU regions, standard terms | 128 | EU regions; contract terms on transfers and notification |
| 1: customer-controlled keys | 19 | Customer-managed keys; for the five most sensitive, an external key manager held by the retailer |
| 2: EU-resident operations | 3 | Certified national hosting for pharmacy data |
| 3: EU-controlled provider | 0 | None needed |

: Sovereignty levels of the 150 workloads [@lzs-handbook-17-1] [@lzs-handbook-17-5] [@lzs-handbook-17-6] {#tbl-levels}

# Register Summary {#sec-register_summary}

<!-- risk-summary -->

Two risks have impact 5 and the lowest likelihood: R-02 and R-03. R-03 is closed because the three pharmacy workloads run in certified national hosting. R-02 is the risk the board accepted: the parent company's legal reach does not go away, so the controls aim at continuity rather than at removing it [@lzs-handbook-17-6].

<!-- risk-matrix -->

# Risks {#sec-risks}

<!-- risk-register -->

# Issues {#sec-issues}

<!-- raid-log -->

**I-01, the first key design.** Customer-managed keys in the provider's key service protect data from other tenants and from careless access. Counsel noted that the provider could still be compelled to use keys it operated. For the five most sensitive workloads the design moved to an external key manager held by the retailer; the provider's services call out to it [@lzs-handbook-17-6]. The decision record of 6 May 2026 holds the options.

# Treatment Plan {#sec-treatment_plan}

| Item | Action | Owner | Due |
| :--- | :--- | :--- | :--- |
| R-01 | Customer-managed keys for the 19 level 1 workloads; external key manager for the five most sensitive; notification commitments in the contract | Deputy chief information security officer | Done in 2026 |
| R-02, A-02 | Exit plans for the important services and a yearly restore test in an alternative environment | Head of cloud platform | First tests in 2027 |
| R-04 | Portable formats for order, stock and payment data; switching rights of the Data Act in the exit plans | Chief architect | 31 December 2027 |
| R-05, D-01 | Key manager in two sites; runbook tested every quarter; services without external key support excluded for these workloads | Deputy chief information security officer | 30 June 2027 |
| R-06 | Levels kept in the inventory; review each January with the strategy, and on new laws, offerings or customers | Chief architect | Each January |
| R-07 | Register of tier 1 providers and exit plans, with DORA practices as the reference | Deputy chief information security officer | 31 December 2027 |

: Treatment plan [@lzs-handbook-17-5] [@lzs-handbook-17-6] [@lzs-handbook-18-6] {#tbl-treatment}

The board rejected moving everything to the provider's sovereign partition. Its catalogue lacked two managed services the order platform uses, and it would have cost about 15 % more [@lzs-handbook-17-4] [@lzs-handbook-17-6]. It would also have left the technology in one supplier's hands, which exit plans and portable formats address better [@lzs-handbook-17-1].

# Monitoring and Review {#sec-monitoring_and_review}

The assessment is an appendix of the infrastructure strategy and is reviewed each January with it [@lzs-handbook-17-6]. This first review, in January 2027, closed R-03 and I-01. It lowered the likelihood of R-04 from 4 to 3: switching charges are prohibited from 12 January 2027 under the Data Act, which leaves cost and effort, not fees, as the barrier [@lzs-handbook-17-2] [@lzs-assumptions]. It added R-07 after guidance from the NIS2 supervisor on provider dependence [@lzs-handbook-18-6] [@lzs-assumptions]. Customers who ask similar questions receive a summary of the two-page answer [@lzs-handbook-17-6]. The executive committee next sees the register on 30 April 2027; the next yearly review is due in January 2028.
