---
title: "Technology Evaluation: The Primary Cloud Provider"
subtitle: "Three providers, fourteen weeks and a recommendation to stay on better terms"
doc_type: tech-eval
question: "Which provider should be Quillmere Retail Group's primary cloud for about 75% of its workloads from February 2026, with a spend expected to grow from about 11 to about 19 million euros a year and exit plans for its important services?"
options:
  - "Incumbent hyperscaler"
  - "Second hyperscaler"
  - "European provider"
scale: "1-5"
recommendation: "Incumbent hyperscaler"
language: en
date: "2025-12-12"
diagram_style: classic
data:
  scores: "data/scores.csv"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Head of cloud platform"
  reviewers:
    - "Chief architect"
    - "Procurement lead for technology"
    - "Deputy chief information security officer"
    - "Finance partner"
  approvers:
    - "CIO"
  history:
    - version: "1.0.0"
      date: "2025-10-31"
      author: "Head of cloud platform"
      changes: "Requirements, short list, proofs of concept with three workloads per provider, scores and recommendation to negotiate with two"
    - version: "1.1.0"
      date: "2025-12-12"
      author: "Head of cloud platform"
      changes: "Final offers after negotiation; commercial and exit scores updated; signature of 8 December 2025 recorded. Sections 1 to 4 stay as approved in October"
---

# Context and Question {#sec-context_and_question}

Quillmere Retail Group chose its primary cloud provider five years ago for a web shop project, without a formal selection. Its three-year commitment ends in January 2026 [@pc-handbook-3-6] [@pc-assumptions]. About 48% of its workloads run there after wave 1 of the data centre exit, and the infrastructure strategy aims at about 75% by 2028 [@pc-handbook-9-1] [@pc-handbook-1-6].

The board's risk committee asked whether the incumbent was still the right choice for three quarters of the estate. The strategy had already set the posture: one primary provider, with exit plans for important services [@pc-handbook-3-6]. The selection answers the committee's question with evidence, and uses the competition to improve the terms whichever provider wins.

Annual spend is expected to rise from about 11 to about 19 million euros over three years. The data centre exit is under way, and a switch of provider would delay it [@pc-handbook-3-6].

<!-- standards -->

# Evaluated Options {#sec-options}

The market has hyperscalers, regional and sovereign clouds, private cloud and colocation, and managed service providers [@pc-handbook-3-1] [@pc-handbook-3-2]. The short list kept one of each kind that could carry the order platform or its recovery.

| Option | What it is | Why it is on the short list |
| :--- | :--- | :--- |
| Incumbent hyperscaler | The current primary provider | Runs 48% of workloads; skills and landing zone in place |
| Second hyperscaler | A global provider with comparable managed services | Offered migration credits; a credible alternative for negotiation |
| European provider | A provider under EU jurisdiction with open-source managed services | Best for standard compute; strong on jurisdiction and portability |

: Short list [@pc-handbook-3-6] {#tbl-options}

The second provider that hosts online analytics was not a candidate for the primary role. Its contract runs to 2027, when the analytics platform is due to move [@pc-handbook-3-3] [@pc-assumptions].

# Criteria and Weights {#sec-criteria_and_weights}

**Requirements first.** A candidate must offer regions in at least two EU countries with three zones each, managed Kubernetes, managed relational databases, object storage with immutability and an AI model catalogue. It must integrate with the retailer's workforce identity and offer exit assistance and data export for important services [@pc-handbook-3-6].

**Fit is a threshold.** A candidate that cannot run the order platform's managed services scores at most 2 on that criterion and cannot be recommended for the primary role, whatever its other scores [@pc-handbook-3-4].

**Weights.** Fit 30%, commercial 30%, risk 25% and exit 15%, agreed by the CIO before any offer was opened [@pc-handbook-3-4]. Each group is split into the sub-criteria of the matrix; their weights are illustrative [@pc-assumptions].

**Evidence.** Every score needs a document, a test result or a reference call. A score without evidence is set to 1 [@pc-handbook-3-4].

# The Proof {#sec-proof}

The team ran proofs of concept with three representative workloads on each short-listed provider, built by the retailer's own engineers [@pc-handbook-3-5].

| Workload | What it tested | Incumbent | Second hyperscaler | European provider |
| :--- | :--- | :--- | :--- | :--- |
| Order service with its managed relational database and cache | Managed services, failover between zones | Passed | Passed | Failed: no managed cache; database failover manual |
| Nightly replenishment batch | Batch on Kubernetes; transfer of 2 TB from colocation | Passed | Passed, two weeks late on network set-up | Passed |
| Restore of order data into a clean account | Immutable storage, export in open formats | Passed | Passed | Passed |

: Proofs of concept [@pc-handbook-3-5] [@pc-assumptions] {#tbl-proof}

One proof took two weeks longer than planned, because the interconnect for the second hyperscaler's batch test was set up late [@pc-handbook-3-6] [@pc-assumptions]. The delay mattered later: it was the reason the negotiators insisted on a clause to move unused commitment into the next year.

## The European provider {#sec-european}

The European provider failed the fit threshold for the managed services the order platform needs. It stayed in the process for two other scenarios: recovery of important services and analytics, where its standard compute rates and open-source services scored best [@pc-handbook-3-6]. It is kept on file for a later decision on the recovery vault.

# Scoring Matrix {#sec-scoring_matrix}

The matrix is generated from `data/scores.csv`. Scores are on a scale of 1 to 5; the commercial and exit scores are those of the final offers of December 2025.

<!-- tech-eval-matrix -->

| Criterion | Incumbent | Second hyperscaler | European provider |
| :--- | :--- | :--- | :--- |
| Fit | Strong; skills in place | Strong; skills to build | Partial; fewer managed services |
| Commercial | Good after negotiation | Good, with migration credits | Best for standard compute |
| Risk | Good; two outages in three years explained | Good | Good; EU jurisdiction |
| Exit | Improved by new clauses | Similar | Strong; open-source services |

: Summary by criterion group [@pc-handbook-3-6] {#tbl-summary}

# Sensitivity Analysis {#sec-sensitivity_analysis}

- **Without the skills criterion.** The incumbent and the second hyperscaler come within a few points. The difference is then made by the cost and the time of moving 48% of the estate during a data centre exit, which the matrix does not price.
- **Commercial at 40%.** The European provider's rates would lift it, but it still fails the fit threshold.
- **Exit at 25%.** The ranking does not change; exit terms were negotiated into both hyperscalers' offers.

The recommendation rests on fit and on the cost of switching, not on the commercial score, which the competition made almost equal [@pc-handbook-3-6].

# Recommendation {#sec-recommendation}

Stay with the incumbent hyperscaler as primary provider on the terms of its final offer [@pc-handbook-3-6]:

- effective rates about **22% lower** for the same bill than under the old agreement;
- a commitment that matches the migration plan, with the right to shift amounts between services;
- **twelve months of exit assistance** and **at least twelve months' notice** of service retirements;
- the eleven clauses the legal team requires, seven of which the old agreement lacked [@pc-handbook-4-3].

The size and terms of the commitment are decided in the business case of this case. The board accepted the result on 4 December 2025, before signature, with the exit plans for important services as a condition [@pc-handbook-3-6] [@pc-assumptions].

# Risks and Mitigations {#sec-risks}

| Risk | Mitigation |
| :--- | :--- |
| Concentration on one provider for 19 of 23 important-service applications | Exit plans and a yearly restore test in an alternative environment [@pc-handbook-18-1] |
| A competition that was only a negotiating tool | Two candidates kept in negotiation until signature; the second hyperscaler's offer was real [@pc-handbook-3-4] |
| Commitment sized on a plan that slips | Confident minimum and carry-over, in the business case [@pc-handbook-4-6] |
| Model access outside enterprise terms | Models only through the provider's catalogue and one developer's enterprise service, behind the model gateway, with no training on retailer data [@pc-handbook-4-5] |

: Risks [@pc-handbook-3-6] {#tbl-risks}

# Cost of the Selection {#sec-cost}

The selection took 14 weeks, from requirements on 1 September to signature on 8 December 2025, and cost about 380,000 euros in internal time and advice [@pc-handbook-3-5] [@pc-handbook-3-6] [@pc-assumptions]. The next selection is due before the following renewal, three years later.
