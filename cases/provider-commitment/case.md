---
title: Choosing the primary provider again and a three-year commitment without lock-in
summary: Five years after a web shop project chose its cloud provider without a selection, the retailer runs a fourteen-week competition, stays with the incumbent at about 22% lower effective rates, commits to a confident minimum of about 38 million euros with a carry-over clause, and needs that clause in the first year.
source:
  title: Enterprise Cloud Strategy Handbook
  url: https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch03-sourcing-models-and-provider-selection.qmd
  section: "3.4, 3.5, 3.6, 4.2, 4.3, 4.4, 4.6"
---
# Choosing the primary provider again and a three-year commitment without lock-in

This is the brief the selection team works from. Facts marked *(handbook 3.6)* or similar come from
the section of the *Enterprise Cloud Strategy Handbook* named in brackets; figures marked *(assumed)*
are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group chose its primary cloud provider five years before this case, for a web shop
project, without a formal selection. Its three-year commitment ends in January 2026. In 2025 about
35% of its workloads ran with that provider, rising to about 48% after wave 1 of the data centre exit,
and a second provider hosted the online division's analytics platform *(handbook 3.1, 3.6, 9.1; dates
assumed)*.

The infrastructure strategy written in the autumn of 2025 set the posture: one primary provider with
exit plans for important services *(handbook 1.6, 3.6)*. The board's risk committee asked whether the
incumbent was still the right choice for 75% of the estate *(handbook 3.6)*.

## 2. Business context and drivers

- **A renewal date.** The old commitment ends in January 2026 *(handbook 3.6; month assumed)*.
- **Growing spend.** Cloud spend of about EUR 11 million a year is expected to reach about 19
  million in 2028 *(handbook 3.6, 4.6)*.
- **An old agreement.** Seven of the eleven clauses the legal team requires in infrastructure
  contracts above EUR 500,000 a year were missing from the old cloud agreement *(handbook 4.3)*.
- **Reservations nobody used.** In the last year of the old commitment use was 96%, but several
  reservations tied to retired instance families had run unused for eight months *(handbook 4.2)*.
- **Exit must stay possible.** The board wants the discount but fears a commitment that would make
  exit plans impossible to use *(handbook 4.6)*.

## 3. Current state

| Area | September 2025 |
| --- | --- |
| Cloud spend | About EUR 11 million a year: about 8.5 million under the primary agreement, the rest with the second provider and outside the agreement *(handbook 4.6)* |
| Primary provider | Chosen five years ago for the web shop, never competed *(handbook 3.6)* |
| Old commitment | Sized for the web shop at signing and grown by amendments *(handbook 4.2)* |
| Second provider | Online analytics until its contract ends in 2027 *(handbook 3.3; year assumed)* |
| SaaS | File transfer, HR and identity; two of them hosted on the primary provider's region *(handbook 3.1)* |
| Migration plan | Waves 2 to 4 in 2026 to early 2028 *(handbook 9.6; years assumed)* |

## 4. The problem

*Is the incumbent still the right primary provider, and how much should the retailer commit to it
without losing the right to leave?* The trap is the forecast. A selection and a commitment are sized
on a migration plan, and migration plans slip.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| A real competition | Candidates in negotiation until signature | At least two *(handbook 3.4)* |
| Evidence for every score | Scores backed by documents, tests or references | All *(handbook 3.4)* |
| Lower rates | Effective rates for the same bill | Lower than the old agreement *(handbook 3.6)* |
| No money lost if the plan slips | Unused commitment after a six-month delay | Nil *(handbook 4.6)* |
| Required clauses | The eleven clauses in the new agreement | Eleven of eleven *(handbook 4.3)* |

## 6. Scope

**In scope:** the selection of the primary provider, the size and terms of the commitment, the
licence review of the migration designs that change the commitment.

**Out of scope:** the exit plans themselves (the exit case), the store network contracts (the store
network case), SaaS selections.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Board risk committee | Concentration on one provider | Asked the question; accepts the result (A) |
| CIO | One primary provider with exit plans | Approves the provider and commitments above EUR 1 million (A) |
| Head of cloud platform | Services, skills, migration | Leads the selection (R) |
| Procurement | Competition and terms | Runs the negotiation (R) |
| Finance | Commitment and forecast | Sizes the commitment with the platform team (R) |
| Legal | Required clauses, exit terms | Approves the contract terms (A) |
| Database platform lead | Licences of the largest clusters | Consulted on the licence review (C) |

## 8. Requirements

1. Select the primary provider against fit, commercial terms, risk and exit, with fit as a threshold.
2. Size a three-year commitment that keeps exit plans usable and survives a delay.
3. Decide how the two largest database clusters move, before the commitment is signed.

## 9. Constraints

- Regions in at least two EU countries with three zones each *(handbook 3.6)*.
- Switching providers would delay the data centre exit *(handbook 3.6)*.
- Proofs of concept use the retailer's own engineers and workloads *(handbook 3.5)*.

## 10. Assumptions and open questions

The calendar, the sub-criteria and scores, the discount bands, the probability of delay used in the
business case and the names of the two database clusters are illustrative; `assumptions.yaml` lists
them.

## 11. What is asked of the architects

1. A **technology evaluation** of the three short-listed providers.
2. A **business case** for the size and terms of the commitment.
3. A **decision record** on the two largest database clusters.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Technology evaluation | Requirement 1 |
| Business case | Requirement 2 |
| Decision record | Requirement 3 |

## Trade-offs accepted

- Concentration on the incumbent, accepted by the board on the condition of tested exit plans
  *(handbook 3.6)*.
- An effective discount about two points lower than a commitment to the full forecast, in return for
  no unused commitment if the migration slips *(handbook 4.6)*.
- One database cluster on dedicated hosts with existing licences, instead of a cheaper-looking move
  to standard instances that would have doubled its licence cost *(handbook 4.4)*.

## What happened

- **The competition paid.** The retailer stayed with the incumbent, at effective rates about 22%
  lower for the same bill, with twelve months of exit assistance and at least twelve months' notice
  of service retirements *(handbook 3.6)*.
- **The first year fell short.** Wave 3 slipped five months because the new store network was late.
  The retailer used about EUR 9.1 million against a first-year minimum of 10 million, and the
  carry-over clause moved the gap to the second year *(handbook 4.6)*.

## Provenance

The facts come from Sections 1.6, 3.1 to 3.6, 4.2 to 4.6, 9.1 and 9.6 of the *Enterprise Cloud
Strategy Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)
- *Cloud and network architecture cases*: [Halving the transfer bill and getting through Black Friday, where the network hides its costs and limits](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/peak-and-transfer/index.html)
