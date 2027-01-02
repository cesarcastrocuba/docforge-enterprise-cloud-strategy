# Infrastructure Principles: Quillmere Retail Group

*The rules every infrastructure design, placement and exception is reviewed against*

2026-07-14
<a id="sec-purpose"></a>

# Purpose and Scope

These are the infrastructure principles of Quillmere Retail Group. They apply to every place a workload can run: the owned primary data centre until it closes, the colocation site, the primary and second public clouds, the 220 store back offices and the four warehouses. They bind the platform teams that build those places and the product teams that place workloads in them [1] [2].

They sit below the enterprise principles of the group and make them concrete for infrastructure. The enterprise principle on resilience by site, for example, becomes IP-05 here, with the second EU region as the place a tier 1 workload recovers to. The infrastructure strategy, approved by the board on 29 January 2026, quotes them; the placement policy applies them; the design authority cites them in every decision and exception [3] [4].

An earlier draft of the strategy ran to 60 pages and listed preferred instance types. Nobody outside the infrastructure department read it. Product choices now live in the standards catalogue; this document keeps only rules that settle recurring choices and that someone could reasonably disagree with [5] [1].

This document follows [TOGAF Standard, 10th Edition, architecture principles](https://www.opengroup.org/togaf). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-principles"></a>

# Principles

The principles below are generated from the data file. Each has a statement, a rationale and implications, in the format the *Enterprise Architecture Handbook* describes; a principle without an implication that teams must act on was removed [1].

## IP-01 · Cloud by default

**Domain:** Technology

### Statement

New and migrated workloads run in the approved primary public cloud unless the placement tests send them elsewhere.

### Rationale

About 75% of workloads in public cloud by 2028 serves elastic peaks, the data centre exit and the cost per order; a default saves an argument per project.

### Implications

A workload placed elsewhere names the placement test it failed; the placement record lives in the inventory; the design authority reviews every exception and every core system.

### Status

Approved

## IP-02 · Sites run what serves their operation

**Domain:** Technology

### Statement

Functions a store or warehouse needs to keep operating without the network run on the site's standard kit and synchronize with the cloud.

### Rationale

Stores must keep selling for two hours without the network; a function that waits for a region cannot meet that, whatever its application's other functions need.

### Implications

Autonomy is tested per function, not per application; an application may run its planning in the cloud and one function at the edge; edge functions run only on the standard kit, never on a store-specific server.

### Status

Approved

## IP-03 · Managed before self-run

**Domain:** Technology

### Statement

A managed service is preferred wherever it meets the workload's requirements.

### Rationale

Every server the retailer runs is one more to patch and staff; managed services free the platform teams for the estate's shared services.

### Implications

A self-run design states which requirement the managed service fails; important services weigh the provider dependence against IP-07.

### Status

Approved

## IP-04 · Everything as code

**Domain:** Technology

### Statement

Infrastructure is defined, changed and recovered from code.

### Rationale

Hand-built accounts and servers cannot be rebuilt in a recovery or in an exit, and their real state is unknown.

### Implications

A manual change in production is an exception with a record; landing zone, network and base images are released from code; a rebuild from code is part of acceptance.

### Status

Approved

## IP-05 · Recoverable by design

**Domain:** Technology

### Statement

Every workload has a tested recovery path that matches the tier of the business service it supports.

### Rationale

NIS2 asks for business continuity and disaster recovery; the board set an impact tolerance for each important business service, proved by test.

### Implications

Recovery tests are part of acceptance; tier 1 workloads fail over to the second EU region; tier 0 services are recovered first.

### Status

Approved

## IP-06 · Identity first

**Domain:** Technology

### Statement

Access to infrastructure goes through the central identity service; there are no shared accounts and no long-lived keys for people.

### Rationale

Standing administrators and long-lived keys are the easiest path into an estate that is moving between places.

### Implications

Administration is just in time; new places, such as a colocation hub or a European provider, join the central identity before they host anything.

### Status

Approved

## IP-07 · Exit is designed

**Domain:** Technology

### Statement

Important business services keep a documented and tested path out of each provider they depend on.

### Rationale

The board accepts concentration on one primary provider only on that condition.

### Implications

Data exports in open formats, portability tests and an alternative environment are funded; for important services exit prevails over convenience.

### Status

Approved

## IP-08 · Pay for what is used

**Domain:** Technology

### Statement

Infrastructure costs are tagged, shown to their owners and charged back.

### Rationale

Owners who see their costs remove what they do not use; untagged costs hide the cost per order.

### Implications

Untagged resources are blocked by the landing zone; platform teams publish a price per service; commitments are sized to a confident minimum.

### Status

Approved

<a id="sec-applying"></a>

# Applying the Principles

<a id="sec-review_tests"></a>

## How a review tests each principle

<a id="tbl-review-tests"></a>**Table 1.** Review questions and evidence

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

<a id="sec-tensions"></a>

## How the principles pull against each other

Every real set of principles has tensions. The strategy states which principle wins in which kind of case, usually by tier of workload [1].

- **IP-03 against IP-07.** Managed services raise dependence on one provider; exit design wants portability. For the important business services, exit prevails: order, stock and payment-related services run on Kubernetes, an open-source relational engine and open table formats. For internal tools, convenience prevails [1] [6].
- **IP-01 against IP-02.** Cloud by default and the edge principle overlap in the stores. The edge principle prevails for the functions a site needs without the network; everything else in a store application follows IP-01.
- **IP-08 against IP-05.** A second region costs money. Tier 1 workloads pay for it; for other tiers the cost of a second region is a decision of the business owner, recorded in the placement record.

<a id="fig-placement-order"></a>

![An application owner answers four tests in a fixed order. Data and law exclude places first. Autonomy per function sends functions that must run without the network to the store kit. Licence and resilience then confirm the default place, the primary cloud, or lead to an exception that the design authority reviews. Every result goes to the placement record in the inventory.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: How a placement is decided

<a id="sec-usage"></a>

## How the principles were used

The seven principles of the November 2025 draft met the placement of the 150 applications at once. Architects applied them to every application in six weeks, and each owner answered the four tests [7]. Cloud by default produced 14 exception requests, nine of them for store systems that had to run without the network [3] [4].

Nine exceptions to one principle meant that the principle was wrong for stores, not that nine owners were. The design authority's review on 25 November 2025 found the same gap from the other side: stores had to keep selling for two hours without the network, and "cloud by default" would have pushed their systems into a region they could not reach [3] [4]. IP-02 was added, and the store exceptions disappeared [3]. Five exceptions remained [4].

**The change of July 2026.** IP-02 first let each application owner answer the autonomy question for the application as a whole. The owner of the price-label application answered that price changes are planned centrally, and the application was placed in the cloud. On 18 June 2026 a WAN outage in a pilot store stopped label printing during a price change, and staff could not relabel promotions for three hours [7] [4]. Version 1.1 states that autonomy is tested per function. Label printing now runs on the store kit, and price planning stays in the cloud.

<a id="sec-standards"></a>

# Standards and Guidelines

Principles are implemented by verifiable standards in the standards catalogue, one of the strategy's three appendices; the catalogue, not this document, names products and versions [5] [3].

<a id="tbl-principle-standards"></a>**Table 2.** Standards that make the principles testable

| Standard | Principle | Status |
| :--- | :--- | :--- |
| Placement record with place, reason and review date for every application | IP-01, IP-02 | Mandatory |
| Store functions that must run offline run on the standard store kit | IP-02 | Mandatory |
| Cloud accounts vended from the landing zone, never built by hand | IP-04, IP-06 | Mandatory |
| Tier 1 workloads fail over to the second EU region; failover tested yearly | IP-05 | Mandatory |
| Daily open-format exports of order, stock and payment data | IP-07 | Mandatory for important services |
| Resources tagged with application, owner and cost centre | IP-08 | Mandatory, enforced by guardrail |
| Managed services listed per workload type | IP-03 | Guideline |

<a id="sec-exceptions"></a>

# Exceptions and Waivers Process

1. The owner requests an exception naming the principle, the workload, the reason and the expiry date [1].
2. The design authority decides within its mandate; exceptions to the five core decisions of the strategy go to the CIO [2].
3. Every exception is registered with an owner; an expired exception is a finding.
4. Each January the strategy review counts exceptions per principle. Many exceptions to one principle mean the principle is wrong or premature [1] [8].

<a id="tbl-exception-examples"></a>**Table 3.** The five exceptions left after IP-02 (illustrative)

| Exception | Principle | Workload | Reason | Expires | Owner |
| :--- | :--- | :--- | :--- | :--- | :--- |
| EX-01 | IP-01 | Legacy ERP | Moves to colocation in wave 4 and stays there until its retirement | 2028-12-31 | ERP programme lead |
| EX-02 | IP-01 | Warehouse management, two systems | Bound to the ERP; colocation until the ERP is retired | 2028-12-31 | Supply chain architect |
| EX-03 | IP-01 | Pharmacy prescription services, three workloads | National health data rules ask for certified hosting in each country | 2027-01-31 | Pharmacy concessions lead |
| EX-04 | IP-03 | Merchandising database cluster | Dedicated hosts with existing licences, decided before the commitment was signed | 2027-12-31 | Database platform lead |
| EX-05 | IP-08 | Virtual desktops for the call centre | Hosted in the primary data centre until their move; no charge-back possible | 2027-06-30 | Workplace lead |

The five exceptions are illustrative [4]. The design authority reports open and expired exceptions to the CIO each quarter, with the roadmap update [8].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.3: Principles for Cloud and Infrastructure*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.5: Roles: Who Owns the Strategy*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.6: Worked Example — Writing the Retailer's Infrastructure Strategy on Four Pages*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
4. DocForge enterprise cloud strategy examples (2026). *An infrastructure strategy on four pages and a place for 150 applications: illustrative assumptions (cases/infrastructure-strategy/assumptions.yaml)*.
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.1: What an Infrastructure Strategy Decides*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 18.4: Portability in Practice*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch18-concentration-exit-and-provider-risk.qmd
7. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 5.6: Worked Example — Placing 150 Applications*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch05-workload-placement-strategy.qmd
8. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 1.4: The Strategy Document and Its Horizon*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
