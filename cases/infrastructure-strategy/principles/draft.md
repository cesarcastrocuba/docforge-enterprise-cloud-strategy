---
title: "Infrastructure Principles: Quillmere Retail Group"
subtitle: "The rules every infrastructure design, placement and exception is reviewed against"
doc_type: principles
scope: "Quillmere Retail Group and the acquired Vantmoor stores: every data centre, colocation site, cloud account, network, store and warehouse, and every team that places a workload"
owner: "Infrastructure design authority"
language: en
date: "2026-07-14"
data:
  principles: "data/principles.yaml"
document_control:
  version: "1.1.0"
  status: "Approved"
  owner: "Chief architect"
  reviewers:
    - "Head of cloud platform"
    - "Network lead"
    - "Deputy chief information security officer"
    - "Head of store operations"
  approvers:
    - "CIO"
  history:
    - version: "0.9.0"
      date: "2025-11-14"
      author: "Chief architect"
      changes: "Seven principles drafted with the infrastructure strategy, from the business goals, the risk appetite and twelve interviews"
    - version: "1.0.0"
      date: "2026-01-29"
      author: "Chief architect"
      changes: "After the design authority's review of 25 November 2025: 'Sites run what serves their operation' added; approved with the strategy by the board"
    - version: "1.1.0"
      date: "2026-07-14"
      author: "Chief architect"
      changes: "After the label printing outage in a pilot store in June 2026: IP-02 now states that autonomy is tested per function, not per application"
---

# Purpose and Scope {#sec-purpose}

These are the infrastructure principles of Quillmere Retail Group. They apply to every place a workload can run: the owned primary data centre until it closes, the colocation site, the primary and second public clouds, the 220 store back offices and the three warehouses. They bind the platform teams that build those places and the product teams that place workloads in them [@is-handbook-1-3] [@is-handbook-1-5].

They sit below the enterprise principles of the group and make them concrete for infrastructure. The enterprise principle on resilience by site, for example, becomes IP-05 here, with the second EU region as the place a tier 1 workload recovers to. The infrastructure strategy, approved by the board on 29 January 2026, quotes them; the placement policy applies them; the design authority cites them in every decision and exception [@is-handbook-1-6] [@is-assumptions].

An earlier draft of the strategy ran to 60 pages and listed preferred instance types. Nobody outside the infrastructure department read it. Product choices now live in the standards catalogue; this document keeps only rules that settle recurring choices and that someone could reasonably disagree with [@is-handbook-1-1] [@is-handbook-1-3].

<!-- standards -->

# Principles {#sec-principles}

The principles below are generated from the data file. Each has a statement, a rationale and implications, in the format the *Enterprise Architecture Handbook* describes; a principle without an implication that teams must act on was removed [@is-handbook-1-3].

<!-- principles -->

# Applying the Principles {#sec-applying}

## How a review tests each principle {#sec-review_tests}

| Principle | Review question | Evidence | A design that fails |
| :--- | :--- | :--- | :--- |
| IP-01 | Which placement test sends it outside the primary cloud? | Placement record in the inventory | A new internal tool on a data centre virtual machine "for now" |
| IP-02 | Which functions must work for two hours without the network? | Autonomy answer per function | A store function that waits for a cloud region |
| IP-03 | Which requirement does the managed service fail? | Requirement and test | A self-run database where the managed one meets the need |
| IP-04 | Can it be rebuilt from code? | Repository and the last rebuild | An account configured by hand in the console |
| IP-05 | Which tier, and when was recovery last tested? | Tier and test record | A tier 1 service with no failover test |
| IP-06 | How do people reach it? | Identity design and access review | A shared administrator account on a colocation host |
| IP-07 | How would this important service leave its provider? | Exit plan reference | Order data held only in a provider-specific format |
| IP-08 | Who sees and pays its cost? | Tags and charge-back line | Untagged resources in a project account |

: Review questions and evidence {#tbl-review-tests}

## How the principles pull against each other {#sec-tensions}

Every real set of principles has tensions. The strategy states which principle wins in which kind of case, usually by tier of workload [@is-handbook-1-3].

- **IP-03 against IP-07.** Managed services raise dependence on one provider; exit design wants portability. For the important business services, exit prevails: order, stock and payment-related services run on Kubernetes, an open-source relational engine and open table formats. For internal tools, convenience prevails [@is-handbook-1-3] [@is-handbook-18-4].
- **IP-01 against IP-02.** Cloud by default and the edge principle overlap in the stores. The edge principle prevails for the functions a site needs without the network; everything else in a store application follows IP-01.
- **IP-08 against IP-05.** A second region costs money. Tier 1 workloads pay for it; for other tiers the cost of a second region is a decision of the business owner, recorded in the placement record.

```diagram
type: dataflow
id: fig-placement-order
title: "How a placement is decided"
orientation: portrait
alt: "An application owner answers four tests in a fixed order. Data and law exclude places first. Autonomy per function sends functions that must run without the network to the store kit. Licence and resilience then confirm the default place, the primary cloud, or lead to an exception that the design authority reviews. Every result goes to the placement record in the inventory."
elements:
  - {id: owner, kind: external, label: "Application owner", at: [0, 0]}
  - {id: law, kind: process, label: "1. Data and law", at: [0, 1]}
  - {id: auto, kind: process, label: "2. Autonomy per function", at: [0, 2]}
  - {id: lic, kind: process, label: "3. Licence, resilience", at: [1, 1]}
  - {id: edge, kind: external, label: "Store kit", at: [1, 2]}
  - {id: da, kind: external, label: "Design authority", at: [2, 1]}
  - {id: inv, kind: store, label: "D1 Placement record", at: [2, 0]}
relations:
  - {from: owner, to: law, label: "Answers"}
  - {from: law, to: auto, label: "Places left"}
  - {from: auto, to: edge, label: "Offline functions"}
  - {from: auto, to: lic, label: "Other functions"}
  - {from: lic, to: da, label: "Exception"}
  - {from: lic, to: inv, label: "Default place"}
  - {from: da, to: inv, label: "Approved place"}
```

## How the principles were used {#sec-usage}

The seven principles of the November 2025 draft met the placement of the 150 applications at once. Architects applied them to every application in six weeks, and each owner answered the four tests [@is-handbook-5-6]. Cloud by default produced 14 exception requests, nine of them for store systems that had to run without the network [@is-handbook-1-6] [@is-assumptions].

Nine exceptions to one principle meant that the principle was wrong for stores, not that nine owners were. The design authority's review on 25 November 2025 found the same gap from the other side: stores had to keep selling for two hours without the network, and "cloud by default" would have pushed their systems into a region they could not reach [@is-handbook-1-6] [@is-assumptions]. IP-02 was added, and the store exceptions disappeared [@is-handbook-1-6]. Five exceptions remained [@is-assumptions].

**The change of July 2026.** IP-02 first let each application owner answer the autonomy question for the application as a whole. The owner of the price-label application answered that price changes are planned centrally, and the application was placed in the cloud. On 18 June 2026 a WAN outage in a pilot store stopped label printing during a price change, and staff could not relabel promotions for three hours [@is-handbook-5-6] [@is-assumptions]. Version 1.1 states that autonomy is tested per function. Label printing now runs on the store kit, and price planning stays in the cloud.

# Standards and Guidelines {#sec-standards}

Principles are implemented by verifiable standards in the standards catalogue, one of the strategy's three appendices; the catalogue, not this document, names products and versions [@is-handbook-1-1] [@is-handbook-1-6].

| Standard | Principle | Status |
| :--- | :--- | :--- |
| Placement record with place, reason and review date for every application | IP-01, IP-02 | Mandatory |
| Store functions that must run offline run on the standard store kit | IP-02 | Mandatory |
| Cloud accounts vended from the landing zone, never built by hand | IP-04, IP-06 | Mandatory |
| Tier 1 workloads fail over to the second EU region; failover tested yearly | IP-05 | Mandatory |
| Daily open-format exports of order, stock and payment data | IP-07 | Mandatory for important services |
| Resources tagged with application, owner and cost centre | IP-08 | Mandatory, enforced by guardrail |
| Managed services listed per workload type | IP-03 | Guideline |

: Standards that make the principles testable {#tbl-principle-standards}

# Exceptions and Waivers Process {#sec-exceptions}

1. The owner requests an exception naming the principle, the workload, the reason and the expiry date [@is-handbook-1-3].
2. The design authority decides within its mandate; exceptions to the five core decisions of the strategy go to the CIO [@is-handbook-1-5].
3. Every exception is registered with an owner; an expired exception is a finding.
4. Each January the strategy review counts exceptions per principle. Many exceptions to one principle mean the principle is wrong or premature [@is-handbook-1-3] [@is-handbook-1-4].

| Exception | Principle | Workload | Reason | Expires | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EX-01 | IP-01 | Legacy ERP | Moves to colocation in wave 4 and stays there until its retirement | 2028-12-31 | ERP programme lead |
| EX-02 | IP-01 | Warehouse management, two systems | Bound to the ERP; colocation until the ERP is retired | 2028-12-31 | Supply chain architect |
| EX-03 | IP-01 | Pharmacy prescription services, three workloads | National health data rules ask for certified hosting in each country | 2027-01-31 | Pharmacy concessions lead |
| EX-04 | IP-03 | Merchandising database cluster | Dedicated hosts with existing licences, decided before the commitment was signed | 2027-12-31 | Database platform lead |
| EX-05 | IP-08 | Virtual desktops for the call centre | Hosted in the primary data centre until their move; no charge-back possible | 2027-06-30 | Workplace lead |

: The five exceptions left after IP-02 (illustrative) {#tbl-exception-examples}

The five exceptions are illustrative [@is-assumptions]. The design authority reports open and expired exceptions to the CIO each quarter, with the roadmap update [@is-handbook-1-4].
