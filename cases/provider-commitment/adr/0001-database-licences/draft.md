# The Merchandising Cluster Moves to Dedicated Hosts with Its Licences; the Customer Cluster Is Replatformed to a Managed Open-Source Database

2025-11-25
<a id="sec-context"></a>

# Context and Problem Statement

Quillmere Retail Group is about to sign a three-year commitment to its primary cloud provider. The commitment model, built by finance and the cloud platform team from the migration forecast, assumed that the two largest database clusters in the primary data centre would move to standard cloud instances [1].

Both clusters run a commercial relational database under licences counted per processor core on the retailer's own hosts. The software asset manager's review found that a one-to-one move to standard instances would count licences under the vendor's cloud rules and double the licence cost of the two clusters: about **900,000 euros a year more** [2] [1]. That amount was in no line of the commitment model.

The estate uses nine database products in 23 versions; the standards catalogue aims at six products and eleven versions within three years [3] [4]. How should each cluster move, before the commitment is signed on 8 December 2025 [5]?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- No licence cost that doubles because of where a workload runs [2].
- A commitment model that matches the designs it pays for [1].
- Fewer database products and versions, as the standards catalogue sets [4].
- Each move fits its application's wave and its owner's capacity to change code.

<a id="sec-options"></a>

# Considered Options

- Both clusters to standard cloud instances with new licences
- Both clusters to dedicated hosts with the licences already owned
- Merchandising cluster to dedicated hosts; customer cluster replatformed to a managed open-source database

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "Merchandising cluster to dedicated hosts; customer cluster replatformed to a managed open-source database", because it removes the licence increase of both clusters and retires one commercial database product where the application can change.

- **Merchandising cluster.** It moves to dedicated hosts in the primary cloud, where the licences already owned count per physical core as they do today. Its application uses features of the commercial engine heavily and its vendor supports no other database [2] [5].
- **Customer cluster.** It is replatformed to the provider's managed service for an open-source relational engine in wave 3. Its application is built in house, and its team has already moved two smaller services to the same engine [2] [5].
- **The commitment model.** Dedicated hosts and the managed database replace the standard instances in the forecast; the design changed before the contract was signed [1].
- **The rule for later waves.** Every migration design includes a licence review, signed by the software asset manager, before its cost enters a forecast [2].

<a id="fig-licences"></a>

![The migration design of each cluster goes to the licence review. For the merchandising cluster the review leads to dedicated hosts with owned licences; for the customer cluster to a managed open-source database in wave 3. Both results update the commitment model before signature.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: A licence review between design and commitment

<a id="sec-consequences"></a>

## Consequences

- Good, because neither cluster's licence cost doubles; the 900,000 euros a year never enter the commitment [1].
- Good, because one commercial database product leaves the customer estate, toward the catalogue's six products [4].
- Neutral, because dedicated hosts are capacity the retailer sizes and pays for whether used or not; the cluster's steady load suits them [6].
- Bad, because the merchandising cluster stays an exception to "managed before self-run" and is patched by the database platform team [5].
- Bad, because the customer cluster's replatforming adds code changes and testing to wave 3, the largest wave.

<a id="sec-confirmation"></a>

## Confirmation

- The software asset manager signs the licence position of each migration design before its forecast is used.
- The quarterly commitment review compares the actual cost of the dedicated hosts and the managed database with the forecast lines.
- The merchandising exception is reviewed each January with the strategy.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-standard"></a>

## Both clusters to standard cloud instances with new licences

- Good, because it is the simplest move and needs no host planning.
- Bad, because it doubles the licence cost of both clusters, about 900,000 euros a year more [1].

<a id="sec-option-dedicated"></a>

## Both clusters to dedicated hosts with the licences already owned

- Good, because licences count as they do today for both [2].
- Bad, because it keeps two commercial clusters and two host fleets to patch, against the catalogue's target.

<a id="sec-option-split"></a>

## Merchandising to dedicated hosts; customer replatformed

- Good, because each cluster gets the answer its application can carry.
- Bad, because the replatforming must be tested in a wave that already holds the replenishment group.

<a id="sec-more"></a>

# More Information

The review happened late, two weeks before signature, because the first commitment model came from instance counts and nobody had asked how the licences would count in the cloud [5]. The rule that every migration design includes a licence review comes from this decision [2].

*The decision above stands as accepted on 25 November 2025. The note below was appended on 26 February 2027, at the review of the first commitment year; nothing above it was edited.*

**Note of 26 February 2027.** The merchandising cluster ran on dedicated hosts from October 2026, in the first part of wave 3. The customer cluster's replatforming moved with the second part of wave 3, which waited five months for the store network; it is planned for the summer of 2027 [7] [5]. The licence increase did not appear in the first year of the commitment.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 4.6: Worked Example — A Three-Year Commitment without Lock-In*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch04-business-cases-contracts-and-licensing.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 4.4: Software Licensing in the Cloud*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch04-business-cases-contracts-and-licensing.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 2.4: Age, Support and Technical Debt*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch02-knowing-the-infrastructure-estate.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 20.1: The Infrastructure Standards Catalogue*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch20-infrastructure-standards-and-lifecycle.qmd
5. DocForge enterprise cloud strategy examples (2026). *Choosing the primary provider again and a three-year commitment without lock-in: illustrative assumptions (cases/provider-commitment/assumptions.yaml)*.
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 5.1: Placement Criteria*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch05-workload-placement-strategy.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 9.6: Worked Example — Planning Waves Two to Four*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch09-migration-and-modernization-portfolio.qmd
