---
title: "The Five Most Sensitive Workloads Use an External Key Manager Held by the Retailer"
doc_type: "adr"
adr_id: 1
status: "accepted"
date: "2026-05-06"
decision_makers:
  - "Deputy chief information security officer"
  - "Chief architect"
consulted:
  - "General counsel"
  - "Data protection officer"
  - "Cloud foundation lead"
  - "Owners of the five workloads"
informed:
  - "Board"
  - "CIO"
tags:
  - "sovereignty"
  - "encryption"
  - "keys"
language: "en"
diagram_style: cloud
---

# Context and Problem Statement {#sec-context}

The board has asked whether the retailer's data is safe from foreign governments [@lzs-handbook-17-6]. The sovereignty assessment places 19 workloads at level 1: data sovereignty with customer-controlled keys and EU processing [@lzs-handbook-17-1] [@lzs-handbook-17-5]. The first design put their keys in the provider's key service, as customer-managed keys.

Counsel noted that the provider could still be compelled to use keys it operated [@lzs-handbook-17-6]. The parent company is subject to foreign orders, and the data sits in EU regions [@lzs-handbook-17-6]. A key the provider operates protects against other tenants and careless access; it does not protect against an order served on the provider. Where should the keys of the most sensitive workloads be held?

<!-- standards -->

# Decision Drivers {#sec-drivers}

- The key must be out of reach of an order served on the provider for the data whose disclosure would harm customers or staff most [@lzs-handbook-17-6].
- Key control in proportion: each step up in control costs latency and operations [@lzs-handbook-17-1].
- The managed services the workloads use must stay available; the sovereign partition lacks two of them [@lzs-handbook-17-4].
- The answer must reach the board within the six weeks of the assessment [@lzs-handbook-17-6].

# Considered Options {#sec-options}

- Customer-managed keys in the provider's key service for all 19 workloads
- External key manager held by the retailer for the five most sensitive workloads
- All 19 workloads in the provider's sovereign partition

# Decision Outcome {#sec-outcome}

Chosen option: "External key manager held by the retailer for the five most sensitive workloads", because it puts the keys out of the provider's reach where disclosure would harm most, and leaves the other workloads on the provider's service, where the effort is lower.

- **The five.** Customer identity, the loyalty programme, customer service records, staff records and the customer zone of the data platform [@lzs-assumptions].
- **How it works.** The provider's storage and database services call out to the key manager for each key operation they need; the key never leaves the retailer's control [@lzs-handbook-17-6].
- **Where it runs.** In the retailer's colocation site, with a second instance in the owned data centre until the second colocation facility opens; each instance can serve alone [@lzs-assumptions].
- **The other fourteen.** Customer-managed keys in the provider's key service, as first designed [@lzs-handbook-17-6].

```diagram
type: deployment
id: fig-keys
title: "Where the keys of level 1 workloads are held"
alt: "In the primary cloud, the five most sensitive workloads use storage and database services that call out to an external key manager held by the retailer in its own sites. The other fourteen level 1 workloads use customer-managed keys in the provider's key service."
nodes:
  - id: cloud
    label: Primary cloud
    technology: EU regions
    contains: [five, other, kms]
  - id: colo
    label: Retailer sites
    technology: Colocation and data centre
    contains: [ekm]
elements:
  - id: five
    kind: container
    label: Five sensitive workloads
    technology: Managed storage and databases
    description: Identity, loyalty, service, staff, customer zone
    at: [0, 0]
  - id: other
    kind: container
    label: Fourteen level 1 workloads
    technology: Managed services
    description: Customer-managed keys
    at: [1, 0]
  - id: kms
    kind: container
    label: Provider key service
    technology: Customer-managed keys
    description: Operated by the provider
    at: [1, 1]
  - id: ekm
    kind: container
    label: External key manager
    technology: Held by the retailer
    description: Keys never leave it
    at: [0, 2]
relations:
  - from: five
    to: ekm
    label: Key calls
    technology: Encrypted
  - from: other
    to: kms
    label: Key calls
    technology: Provider API
```

## Consequences {#sec-consequences}

- Good, because an order served on the provider cannot reach the keys of the five workloads; the provider can be compelled to hand over only ciphertext [@lzs-handbook-17-6].
- Good, because the five keep the managed services they use today [@lzs-handbook-17-4].
- Bad, because every key operation of the five crosses to the colocation sites, which adds latency to some operations [@lzs-handbook-17-6].
- Bad, because the key manager is a new system to run, with a new operations runbook; if it fails, the five stop even when the cloud is healthy [@lzs-handbook-17-6].
- Neutral, because the other fourteen workloads keep a residual exposure that the board accepts with the rest [@lzs-handbook-17-6].

## Confirmation {#sec-confirmation}

- Each of the five passes a test in which the key manager refuses a request and the data stays unreadable.
- The runbook is tested every quarter, failing one instance over to the other.
- The yearly sovereignty review in January checks which workloads hold level 1 keys and where.

# Pros and Cons of the Options {#sec-pros-cons}

## Customer-managed keys in the provider's key service for all 19 {#sec-option-cmk}

- Good, because it is the simplest design and needs no new system.
- Bad, because the provider operates the keys and can be compelled to use them [@lzs-handbook-17-6].

## External key manager for the five most sensitive {#sec-option-ekm}

- Good, because the keys that matter most are out of the provider's reach.
- Bad, because of latency, a new system to operate and a dependency on services that support external keys.

## All 19 in the sovereign partition {#sec-option-partition}

- Good, because operations are run by the provider's EU entity [@lzs-handbook-17-4].
- Bad, because its catalogue lacks two managed services the order platform uses, it would cost about 15 % more, and updates and key services still depend on the parent's global systems [@lzs-handbook-17-4] [@lzs-handbook-17-6].

# More Information {#sec-more}

The decision goes into the two-page answer to the board, with the levels, the controls and the risk accepted [@lzs-handbook-17-6]. The risk register of the sovereignty assessment records the key manager's own risk.
