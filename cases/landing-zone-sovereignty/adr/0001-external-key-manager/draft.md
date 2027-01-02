# The Five Most Sensitive Workloads Use an External Key Manager Held by the Retailer

2026-05-06
<a id="sec-context"></a>

# Context and Problem Statement

The board has asked whether the retailer's data is safe from foreign governments [1]. The sovereignty assessment places 19 workloads at level 1: data sovereignty with customer-controlled keys and EU processing [2] [3]. The first design put their keys in the provider's key service, as customer-managed keys.

Counsel noted that the provider could still be compelled to use keys it operated [1]. The parent company is subject to foreign orders, and the data sits in EU regions [1]. A key the provider operates protects against other tenants and careless access; it does not protect against an order served on the provider. Where should the keys of the most sensitive workloads be held?

This document follows [MADR 4.0.0](https://adr.github.io/madr/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-drivers"></a>

# Decision Drivers

- The key must be out of reach of an order served on the provider for the data whose disclosure would harm customers or staff most [1].
- Key control in proportion: each step up in control costs latency and operations [2].
- The managed services the workloads use must stay available; the sovereign partition lacks two of them [4].
- The answer must reach the board within the six weeks of the assessment [1].

<a id="sec-options"></a>

# Considered Options

- Customer-managed keys in the provider's key service for all 19 workloads
- External key manager held by the retailer for the five most sensitive workloads
- All 19 workloads in the provider's sovereign partition

<a id="sec-outcome"></a>

# Decision Outcome

Chosen option: "External key manager held by the retailer for the five most sensitive workloads", because it puts the keys out of the provider's reach where disclosure would harm most, and leaves the other workloads on the provider's service, where the effort is lower.

- **The five.** Customer identity, the loyalty programme, customer service records, staff records and the customer zone of the data platform [5].
- **How it works.** The provider's storage and database services call out to the key manager for each key operation they need; the key never leaves the retailer's control [1].
- **Where it runs.** In the retailer's colocation site, with a second instance in the owned data centre until the second colocation facility opens; each instance can serve alone [5].
- **The other fourteen.** Customer-managed keys in the provider's key service, as first designed [1].

<a id="fig-keys"></a>

![In the primary cloud, the five most sensitive workloads use storage and database services that call out to an external key manager held by the retailer in its own sites. The other fourteen level 1 workloads use customer-managed keys in the provider's key service.](draft_files/diagram-1.svg)

Figure 1. Deployment diagram: Where the keys of level 1 workloads are held

<a id="sec-consequences"></a>

## Consequences

- Good, because an order served on the provider cannot reach the keys of the five workloads; the provider can be compelled to hand over only ciphertext [1].
- Good, because the five keep the managed services they use today [4].
- Bad, because every key operation of the five crosses to the colocation sites, which adds latency to some operations [1].
- Bad, because the key manager is a new system to run, with a new operations runbook; if it fails, the five stop even when the cloud is healthy [1].
- Neutral, because the other fourteen workloads keep a residual exposure that the board accepts with the rest [1].

<a id="sec-confirmation"></a>

## Confirmation

- Each of the five passes a test in which the key manager refuses a request and the data stays unreadable.
- The runbook is tested every quarter, failing one instance over to the other.
- The yearly sovereignty review in January checks which workloads hold level 1 keys and where.

<a id="sec-pros-cons"></a>

# Pros and Cons of the Options

<a id="sec-option-cmk"></a>

## Customer-managed keys in the provider's key service for all 19

- Good, because it is the simplest design and needs no new system.
- Bad, because the provider operates the keys and can be compelled to use them [1].

<a id="sec-option-ekm"></a>

## External key manager for the five most sensitive

- Good, because the keys that matter most are out of the provider's reach.
- Bad, because of latency, a new system to operate and a dependency on services that support external keys.

<a id="sec-option-partition"></a>

## All 19 in the sovereign partition

- Good, because operations are run by the provider's EU entity [4].
- Bad, because its catalogue lacks two managed services the order platform uses, it would cost about 15 % more, and updates and key services still depend on the parent's global systems [4] [1].

<a id="sec-more"></a>

# More Information

The decision goes into the two-page answer to the board, with the levels, the controls and the risk accepted [1]. The risk register of the sovereignty assessment records the key manager's own risk.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 17.6: Worked Example — Answering the Board's Sovereignty Question*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch17-sovereignty-regulation-and-data-residency.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 17.1: Sovereignty: Data, Operations and Technology*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch17-sovereignty-regulation-and-data-residency.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 17.5: Assessing a Sovereignty Requirement*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch17-sovereignty-regulation-and-data-residency.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 17.4: Sovereign Offerings and Their Limits*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch17-sovereignty-regulation-and-data-residency.qmd
5. DocForge enterprise cloud strategy examples (2026). *A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty: illustrative assumptions (cases/landing-zone-sovereignty/assumptions.yaml)*.
