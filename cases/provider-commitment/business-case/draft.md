---
title: "Business Case: A Three-Year Commitment to the Primary Cloud"
doc_type: "business-case"
subtitle: "Five Case Model, full business case for the size and terms of the commitment to the primary provider from February 2026"
proposal: "Commit about 38 million euros over three years to the primary cloud provider, with yearly minimums of 10, 13 and 15 million euros, a one-time carry-over of unused amounts, marketplace purchases counted up to a fifth and partial release when the provider retires a service or changes data location terms"
stage: "fbc"
sponsor: "CIO"
currency: "EUR thousand"
discount_rate: 8
version: "1.1.0"
status: "Approved"
owner: "Head of cloud platform"
language: "en"
date: "2027-02-26"
data:
  objectives: "data/objectives.yaml"
  csfs: "data/csfs.yaml"
  options: "data/options.csv"
  cashflows: "data/cashflows.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of cloud platform"
  reviewers:
    - "Finance partner"
    - "Procurement lead for technology"
    - "General counsel"
    - "Chief architect"
  approvers:
    - "CIO"
    - "Chief financial officer"
  history:
    - version: "1.0.0"
      date: "2025-11-28"
      author: "Head of cloud platform"
      changes: "Options, appraisal with a six-month delay, clauses and recommendation; approved before signature"
    - version: "1.1.0"
      date: "2027-02-26"
      author: "Head of cloud platform"
      changes: "First-year review added: about 9.1 million euros used against the 10 million minimum; the gap carried over. The cases of version 1.0 are unchanged"
---

# Executive Summary {#sec-executive_summary}

Quillmere Retail Group asks the CIO and the chief financial officer to approve a three-year commitment to its primary cloud provider, chosen again after a fourteen-week selection [@pc-handbook-3-6]. The old commitment ends in January 2026; the new one runs from February 2026 to January 2029 [@pc-assumptions].

The recommendation is a **confident minimum**: about **38 million euros** over three years, about 80% of the migration forecast of about 47 million, with yearly minimums of 10, 13 and 15 million euros [@pc-handbook-4-6]. Its discount band is about two points lower than a commitment to the full forecast. In return, a delay of six months in the migration leaves no commitment unused, while the full forecast would leave about 3.5 million euros unused [@pc-handbook-4-6].

Once the chance of such a delay is counted, the confident minimum is worth more than the full forecast, and much more than a one-year commitment followed by a second selection. It also keeps the right to use the exit plans the board made a condition of the selection [@pc-handbook-3-6].

<!-- standards -->

# Strategic Case {#sec-strategic_case}

The infrastructure strategy places about 75% of workloads in the primary public cloud by 2028 and accepts concentration on one provider with tested exit plans [@pc-handbook-1-6]. Cloud spend is about 11 million euros a year today: about 8.5 million under the primary agreement, the rest with the second provider and in purchases outside the agreement. The forecast rises to about 19 million in the third year as waves 2 to 4 move [@pc-handbook-4-6].

| Commitment year | February to January | Forecast under the agreement | Confident minimum |
| :--- | :--- | ---: | ---: |
| 1 | 2026-2027 | 11.5 | 10 |
| 2 | 2027-2028 | 16.5 | 13 |
| 3 | 2028-2029 | 19.0 | 15 |
| Total | | 47.0 | 38 |

: Forecast and minimums in EUR million [@pc-handbook-4-6] [@pc-assumptions] {#tbl-forecast}

Two lessons of the old agreement shape this one. It was sized for a web shop at signing and grown by amendments; in its last year use was 96%, but reservations tied to retired instance families ran unused for eight months [@pc-handbook-4-2]. And seven of the eleven clauses the legal team requires in infrastructure contracts above 500,000 euros a year were missing from it [@pc-handbook-4-3].

<!-- spending-objectives -->

# Economic Case {#sec-economic_case}

<!-- critical-success-factors -->

<!-- options-longlist -->

**How benefits and costs are counted.** Paying as used under the new agreement's rates is the baseline, with no cost or benefit of its own; the selection's rate reduction of about 22% applies to every option and is not counted here [@pc-handbook-3-6]. The benefits of a commitment are its discount band on the forecast spend: about 16% for the confident minimum and about 8% for a one-year commitment [@pc-assumptions]. Each carries about 60,000 euros a year of commitment management; the one-year option also carries a second selection and its transition, about 380,000 euros counted in its second year, and no discount after its first year, because its later terms are unknown [@pc-handbook-3-6] [@pc-assumptions].

<!-- economic-appraisal -->

**Why the full forecast left the short list.** A commitment to the full forecast of about 47 million euros would have earned a discount band about two points higher, about 18%, or about 940,000 euros more over three years [@pc-handbook-4-6] [@pc-assumptions]. But a six-month delay of one wave would leave about 3.5 million euros unused. Finance put the chance of such a delay at 40%, an expected loss of about 1.4 million euros, more than the extra discount. The full forecast fails value for money and affordability, and its first-year minimum of about 12 million euros would have been the first to break.

## What would change the answer {#sec-sensitivity}

| Case | Confident minimum | Full forecast | What it means |
| :--- | :--- | :--- | :--- |
| As appraised, 40% chance of a six-month delay | Expected unused nil | Expected unused about 1.4 million euros, more than its extra discount | Confident minimum |
| No delay at all | About 0.94 million euros less discount | Higher value | Full forecast, if the plan were certain |
| Chance of delay about one in four | About equal | About equal | The break-even |
| A twelve-month delay | Some unused after carry-over | About 7 million euros at risk | Confident minimum by far |

: Sensitivity to the chance and length of a delay [@pc-assumptions] {#tbl-sensitivity}

**The chance of a slip decides the case.** The full forecast wins only if the migration is almost certain to run on time. Waves 2 to 4 depend on a new store network, on the ERP interfaces and on 19 dependency groups; no one in the room would put the chance of a six-month slip below one in four [@pc-handbook-9-6] [@pc-assumptions].

## How the benefits arise {#sec-benefits_map}

| Enabler | Change | Benefit | Measure |
| :--- | :--- | :--- | :--- |
| Yearly minimums at 80% of forecast | Commitment below the plan, not at it | Discount without unused amounts | Use of the yearly minimum |
| Carry-over once | A short year moves to the next | No loss when a wave slips | Unused amount after carry-over |
| Right to shift amounts between services | Commitment follows the architecture | No stranded reservations | Reservations unused for 30 days |
| Partial release | Commitment shrinks if the provider retires a service or changes data location terms | Exit plans stay usable | Release terms in the agreement |

: Benefits map [@pc-handbook-4-2] [@pc-handbook-4-6] {#tbl-benefits}

# Commercial Case {#sec-commercial_case}

The agreement carries all eleven required clauses, among them exit assistance for twelve months, at least twelve months' notice of service retirements, data export in open formats for important services, data location in EU regions and notice of changes to subcontractors [@pc-handbook-3-6] [@pc-handbook-4-3] [@pc-assumptions]. Exit assistance and data export terms are attached as a schedule [@pc-handbook-4-6].

The commitment terms are four:

1. Yearly minimums of 10, 13 and 15 million euros.
2. Unused amounts can move to the next year once.
3. Marketplace purchases count for up to a fifth of the total.
4. The commitment is released in part if the provider retires a service the retailer uses or changes data location terms [@pc-handbook-4-6].

Model access is part of the agreement: models are used only through the provider's catalogue and one developer's enterprise service, both behind the retailer's model gateway, under enterprise terms that exclude training on the retailer's data [@pc-handbook-4-5].

# Financial Case {#sec-financial_case}

The yearly minimums fit the cloud budget of the infrastructure plan. A shortfall below a minimum after carry-over would be paid from the cloud budget of the following year, so the register flags any quarter in which use runs more than 10% below the pro-rata minimum [@pc-assumptions]. The licence review of the migration designs is part of the commitment: the decision record of this case shows how the two largest database clusters changed the forecast before signature [@pc-handbook-4-4].

# Management Case {#sec-management_case}

The head of cloud platform owns the commitment register; finance reviews it with the platform team every quarter; the CIO approves any change to commitments above one million euros [@pc-handbook-4-6] [@pc-handbook-15-5].

| Milestone | Date | Evidence |
| :--- | :--- | :--- |
| Board accepts the selection | 4 December 2025 | Minutes; exit plans as a condition |
| Signature | 8 December 2025 | Agreement with the clause schedule |
| Commitment starts | 1 February 2026 | Register opened |
| First-year review | February 2027 | Use against the 10 million minimum |
| Next selection | Before the renewal of February 2029 | Requirements approved by mid-2028 |

: Delivery plan [@pc-assumptions] {#tbl-delivery}

## First-year review, February 2027 {#sec-first-year}

Wave 3 slipped by five months because the new store network was late. The programme moved store-facing services only for stores already on the new network, and the rest waited [@pc-handbook-4-6] [@pc-handbook-9-6]. In the first commitment year the retailer used about **9.1 million euros** against the minimum of **10 million**. The carry-over clause moved the gap of about 0.9 million euros to the second year, and no money was lost [@pc-handbook-4-6].

Without the clause that amount would have been lost. The negotiators had insisted on it only because one proof of concept in the selection had taken two weeks longer than planned [@pc-handbook-3-6]. Had the full forecast been committed, the first year's minimum would have been about 12 million euros and the gap close to 3 million [@pc-assumptions].

The review kept the minimums as signed and made the register a standing item of the cloud platform team's quarterly review [@pc-handbook-4-6].
