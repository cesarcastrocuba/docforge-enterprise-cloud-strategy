---
title: "The Merchandising Cluster Moves to Dedicated Hosts with Its Licences; the Customer Cluster Is Replatformed to a Managed Open-Source Database"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2025-11-25"
decision_makers:
  - "Head of cloud platform"
  - "Chief architect"
consulted:
  - "Database platform lead"
  - "Software asset manager"
  - "Owners of the merchandising and customer applications"
  - "Finance partner"
informed:
  - "CIO"
  - "Procurement lead for technology"
tags:
  - "licensing"
  - "databases"
  - "commitment"
language: "en"
diagram_style: classic
---

# Context and Problem Statement {#sec-context}

Quillmere Retail Group is about to sign a three-year commitment to its primary cloud provider. The commitment model, built by finance and the cloud platform team from the migration forecast, assumed that the two largest database clusters in the primary data centre would move to standard cloud instances [@pc-handbook-4-6].

Both clusters run a commercial relational database under licences counted per processor core on the retailer's own hosts. The software asset manager's review found that a one-to-one move to standard instances would count licences under the vendor's cloud rules and double the licence cost of the two clusters: about **900,000 euros a year more** [@pc-handbook-4-4] [@pc-handbook-4-6]. That amount was in no line of the commitment model.

The estate uses nine database products in 23 versions; the standards catalogue aims at six products and eleven versions within three years [@pc-handbook-2-4] [@pc-handbook-20-1]. How should each cluster move, before the commitment is signed on 8 December 2025 [@pc-assumptions]?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- No licence cost that doubles because of where a workload runs [@pc-handbook-4-4].
- A commitment model that matches the designs it pays for [@pc-handbook-4-6].
- Fewer database products and versions, as the standards catalogue sets [@pc-handbook-20-1].
- Each move fits its application's wave and its owner's capacity to change code.

# Considered Options {#sec-options}

- Both clusters to standard cloud instances with new licences
- Both clusters to dedicated hosts with the licences already owned
- Merchandising cluster to dedicated hosts; customer cluster replatformed to a managed open-source database

# Decision Outcome {#sec-outcome}

Chosen option: "Merchandising cluster to dedicated hosts; customer cluster replatformed to a managed open-source database", because it removes the licence increase of both clusters and retires one commercial database product where the application can change.

- **Merchandising cluster.** It moves to dedicated hosts in the primary cloud, where the licences already owned count per physical core as they do today. Its application uses features of the commercial engine heavily and its vendor supports no other database [@pc-handbook-4-4] [@pc-assumptions].
- **Customer cluster.** It is replatformed to the provider's managed service for an open-source relational engine in wave 3. Its application is built in house, and its team has already moved two smaller services to the same engine [@pc-handbook-4-4] [@pc-assumptions].
- **The commitment model.** Dedicated hosts and the managed database replace the standard instances in the forecast; the design changed before the contract was signed [@pc-handbook-4-6].
- **The rule for later waves.** Every migration design includes a licence review, signed by the software asset manager, before its cost enters a forecast [@pc-handbook-4-4].

```diagram
type: dataflow
id: fig-licences
title: "A licence review between design and commitment"
orientation: portrait
alt: "The migration design of each cluster goes to the licence review. For the merchandising cluster the review leads to dedicated hosts with owned licences; for the customer cluster to a managed open-source database in wave 3. Both results update the commitment model before signature."
elements:
  - {id: design, kind: external, label: "Migration design", at: [0, 0]}
  - {id: review, kind: process, label: "1. Licence review", at: [0, 1]}
  - {id: merch, kind: external, label: "Dedicated hosts", at: [1, 0]}
  - {id: cust, kind: external, label: "Managed open-source DB", at: [1, 2]}
  - {id: model, kind: process, label: "2. Update forecast", at: [1, 1]}
  - {id: commit, kind: store, label: "D1 Commitment model", at: [2, 1]}
relations:
  - {from: design, to: review, label: "Two clusters"}
  - {from: review, to: merch, label: "Merchandising"}
  - {from: review, to: cust, label: "Customer"}
  - {from: merch, to: model, label: "Host cost"}
  - {from: cust, to: model, label: "Service cost"}
  - {from: model, to: commit, label: "Before signature"}
```

## Consequences {#sec-consequences}

- Good, because neither cluster's licence cost doubles; the 900,000 euros a year never enter the commitment [@pc-handbook-4-6].
- Good, because one commercial database product leaves the customer estate, toward the catalogue's six products [@pc-handbook-20-1].
- Neutral, because dedicated hosts are capacity the retailer sizes and pays for whether used or not; the cluster's steady load suits them [@pc-handbook-5-1].
- Bad, because the merchandising cluster stays an exception to "managed before self-run" and is patched by the database platform team [@pc-assumptions].
- Bad, because the customer cluster's replatforming adds code changes and testing to wave 3, the largest wave.

## Confirmation {#sec-confirmation}

- The software asset manager signs the licence position of each migration design before its forecast is used.
- The quarterly commitment review compares the actual cost of the dedicated hosts and the managed database with the forecast lines.
- The merchandising exception is reviewed each January with the strategy.

# Pros and Cons of the Options {#sec-pros-cons}

## Both clusters to standard cloud instances with new licences {#sec-option-standard}

- Good, because it is the simplest move and needs no host planning.
- Bad, because it doubles the licence cost of both clusters, about 900,000 euros a year more [@pc-handbook-4-6].

## Both clusters to dedicated hosts with the licences already owned {#sec-option-dedicated}

- Good, because licences count as they do today for both [@pc-handbook-4-4].
- Bad, because it keeps two commercial clusters and two host fleets to patch, against the catalogue's target.

## Merchandising to dedicated hosts; customer replatformed {#sec-option-split}

- Good, because each cluster gets the answer its application can carry.
- Bad, because the replatforming must be tested in a wave that already holds the replenishment group.

# More Information {#sec-more}

The review happened late, two weeks before signature, because the first commitment model came from instance counts and nobody had asked how the licences would count in the cloud [@pc-assumptions]. The rule that every migration design includes a licence review comes from this decision [@pc-handbook-4-4].

*The decision above stands as accepted on 25 November 2025. The note below was appended on 26 February 2027, at the review of the first commitment year; nothing above it was edited.*

**Note of 26 February 2027.** The merchandising cluster ran on dedicated hosts from October 2026, in the first part of wave 3. The customer cluster's replatforming moved with the second part of wave 3, which waited five months for the store network; it is planned for the summer of 2027 [@pc-handbook-9-6] [@pc-assumptions]. The licence increase did not appear in the first year of the commitment.
