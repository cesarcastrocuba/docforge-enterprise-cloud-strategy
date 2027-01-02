# Technology Evaluation: The Primary Cloud Provider

*Three providers, fourteen weeks and a recommendation to stay on better terms*

2025-12-12
<a id="sec-context_and_question"></a>

# Context and Question

Quillmere Retail Group chose its primary cloud provider five years ago for a web shop project, without a formal selection. Its three-year commitment ends in January 2026 [1] [2]. About 48% of its workloads run there after wave 1 of the data centre exit, and the infrastructure strategy aims at about 75% by 2028 [3] [4].

The board's risk committee asked whether the incumbent was still the right choice for three quarters of the estate. The strategy had already set the posture: one primary provider, with exit plans for important services [1]. The selection answers the committee's question with evidence, and uses the competition to improve the terms whichever provider wins.

Annual spend is expected to rise from about 11 to about 19 million euros over three years. The data centre exit is under way, and a switch of provider would delay it [1].

This document follows Multi-criteria decision analysis (MCDA) and [ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-options"></a>

# Evaluated Options

The market has hyperscalers, regional and sovereign clouds, private cloud and colocation, and managed service providers [5] [6]. The short list kept one of each kind that could carry the order platform or its recovery.

<a id="tbl-options"></a>**Table 1.** Short list [1]

| Option | What it is | Why it is on the short list |
| :--- | :--- | :--- |
| Incumbent hyperscaler | The current primary provider | Runs 48% of workloads; skills and landing zone in place |
| Second hyperscaler | A global provider with comparable managed services | Offered migration credits; a credible alternative for negotiation |
| European provider | A provider under EU jurisdiction with open-source managed services | Best for standard compute; strong on jurisdiction and portability |

The second provider that hosts online analytics was not a candidate for the primary role. Its contract runs to 2027, when the analytics platform is due to move [7] [2].

<a id="sec-criteria_and_weights"></a>

# Criteria and Weights

**Requirements first.** A candidate must offer regions in at least two EU countries with three zones each, managed Kubernetes, managed relational databases, object storage with immutability and an AI model catalogue. It must integrate with the retailer's workforce identity and offer exit assistance and data export for important services [1].

**Fit is a threshold.** A candidate that cannot run the order platform's managed services scores at most 2 on that criterion and cannot be recommended for the primary role, whatever its other scores [8].

**Weights.** Fit 30%, commercial 30%, risk 25% and exit 15%, agreed by the CIO before any offer was opened [8]. Each group is split into the sub-criteria of the matrix; their weights are illustrative [2].

**Evidence.** Every score needs a document, a test result or a reference call. A score without evidence is set to 1 [8].

<a id="sec-proof"></a>

# The Proof

The team ran proofs of concept with three representative workloads on each short-listed provider, built by the retailer's own engineers [9].

<a id="tbl-proof"></a>**Table 2.** Proofs of concept [9] [2]

| Workload | What it tested | Incumbent | Second hyperscaler | European provider |
| :--- | :--- | :--- | :--- | :--- |
| Order service with its managed relational database and cache | Managed services, failover between zones | Passed | Passed | Failed: no managed cache; database failover manual |
| Nightly replenishment batch | Batch on Kubernetes; transfer of 2 TB from colocation | Passed | Passed, two weeks late on network set-up | Passed |
| Restore of order data into a clean account | Immutable storage, export in open formats | Passed | Passed | Passed |

One proof took two weeks longer than planned, because the interconnect for the second hyperscaler's batch test was set up late [1] [2]. The delay mattered later: it was the reason the negotiators insisted on a clause to move unused commitment into the next year.

<a id="sec-european"></a>

## The European provider

The European provider failed the fit threshold for the managed services the order platform needs. It stayed in the process for two other scenarios: recovery of important services and analytics, where its standard compute rates and open-source services scored best [1]. It is kept on file for a later decision on the recovery vault.

<a id="sec-scoring_matrix"></a>

# Scoring Matrix

The matrix is generated from `data/scores.csv`. Scores are on a scale of 1 to 5; the commercial and exit scores are those of the final offers of December 2025.

| Criterion | Group | Weight | Incumbent hyperscaler | Second hyperscaler | European provider |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Managed services the order platform needs | Fit | 12% | 5 | 5 | 2 |
| Skills and tooling already in place | Fit | 10% | 5 | 2 | 1 |
| Regions and zones in two EU countries | Fit | 8% | 4 | 4 | 4 |
| Effective rates for the forecast bill | Commercial | 20% | 4 | 4 | 5 |
| Flexibility of the commitment | Commercial | 10% | 4 | 3 | 3 |
| Operational record and transparency | Risk | 10% | 4 | 4 | 4 |
| Jurisdiction and data location terms | Risk | 8% | 3 | 3 | 5 |
| Financial strength and supply chain | Risk | 7% | 5 | 5 | 3 |
| Exit assistance and data export | Exit | 8% | 4 | 4 | 4 |
| Portability of the services used | Exit | 7% | 3 | 3 | 5 |
| **Weighted Total** |  |  | **4.14** | 3.74 | 3.64 |
| **Rank** |  |  | **1** | 2 | 3 |

<a id="tbl-summary"></a>**Table 4.** Summary by criterion group [1]

| Criterion | Incumbent | Second hyperscaler | European provider |
| :--- | :--- | :--- | :--- |
| Fit | Strong; skills in place | Strong; skills to build | Partial; fewer managed services |
| Commercial | Good after negotiation | Good, with migration credits | Best for standard compute |
| Risk | Good; two outages in three years explained | Good | Good; EU jurisdiction |
| Exit | Improved by new clauses | Similar | Strong; open-source services |

<a id="sec-sensitivity_analysis"></a>

# Sensitivity Analysis

- **Without the skills criterion.** The incumbent and the second hyperscaler come within a few points. The difference is then made by the cost and the time of moving 48% of the estate during a data centre exit, which the matrix does not price.
- **Commercial at 40%.** The European provider's rates would lift it, but it still fails the fit threshold.
- **Exit at 25%.** The ranking does not change; exit terms were negotiated into both hyperscalers' offers.

The recommendation rests on fit and on the cost of switching, not on the commercial score, which the competition made almost equal [1].

<a id="sec-recommendation"></a>

# Recommendation

Stay with the incumbent hyperscaler as primary provider on the terms of its final offer [1]:

- effective rates about **22% lower** for the same bill than under the old agreement;
- a commitment that matches the migration plan, with the right to shift amounts between services;
- **twelve months of exit assistance** and **at least twelve months' notice** of service retirements;
- the eleven clauses the legal team requires, seven of which the old agreement lacked [10].

The size and terms of the commitment are decided in the business case of this case. The board accepted the result on 4 December 2025, before signature, with the exit plans for important services as a condition [1] [2].

<a id="sec-risks"></a>

# Risks and Mitigations

<a id="tbl-risks"></a>**Table 5.** Risks [1]

| Risk | Mitigation |
| :--- | :--- |
| Concentration on one provider for 19 of 23 important-service applications | Exit plans and a yearly restore test in an alternative environment [11] |
| A competition that was only a negotiating tool | Two candidates kept in negotiation until signature; the second hyperscaler's offer was real [8] |
| Commitment sized on a plan that slips | Confident minimum and carry-over, in the business case [12] |
| Model access outside enterprise terms | Models only through the provider's catalogue and one developer's enterprise service, behind the model gateway, with no training on retailer data [13] |

<a id="sec-cost"></a>

# Cost of the Selection

The selection took 14 weeks, from requirements on 1 September to signature on 8 December 2025, and cost about 380,000 euros in internal time and advice [9] [1] [2]. The next selection is due before the following renewal, three years later.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 3.6: Worked Example — Choosing the Primary Provider Again after Five Years*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch03-sourcing-models-and-provider-selection.qmd
2. DocForge enterprise cloud strategy examples (2026). *Choosing the primary provider again and a three-year commitment without lock-in: illustrative assumptions (cases/provider-commitment/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 9.1: Dispositions: the Seven Rs*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch09-migration-and-modernization-portfolio.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.6: Worked Example — Writing the Retailer's Infrastructure Strategy on Four Pages*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 3.1: The Market: Hyperscalers, Regional and Sovereign Clouds*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch03-sourcing-models-and-provider-selection.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 3.2: Private Cloud, Colocation and Managed Services*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch03-sourcing-models-and-provider-selection.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 3.3: Primary Provider, Multi-Provider and Best of Breed*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch03-sourcing-models-and-provider-selection.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 3.4: Selection Criteria and Due Diligence*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch03-sourcing-models-and-provider-selection.qmd
9. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 3.5: Running a Provider Selection*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch03-sourcing-models-and-provider-selection.qmd
10. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 4.3: Contract Terms That Matter*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch04-business-cases-contracts-and-licensing.qmd
11. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.1: Concentration Risk*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
12. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 4.6: Worked Example — A Three-Year Commitment without Lock-In*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch04-business-cases-contracts-and-licensing.qmd
13. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 4.5: Contracts with AI Model Providers*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch04-business-cases-contracts-and-licensing.qmd
