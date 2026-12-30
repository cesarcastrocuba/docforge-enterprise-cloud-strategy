---
title: An infrastructure strategy on four pages and a place for 150 applications
summary: The retailer writes its infrastructure strategy in ten weeks, finds in review that "cloud by default" would push store systems into the cloud, adds an edge principle, places 150 applications, and learns in a store pilot that autonomy must be tested per function, not per application.
source:
  title: Enterprise Cloud Strategy Handbook
  url: https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch01-cloud-and-infrastructure-strategy-foundations.qmd
  section: "1.3, 1.6, 5.5, 5.6"
---
# An infrastructure strategy on four pages and a place for 150 applications

This is the brief the infrastructure strategy group works from. Facts marked *(handbook 1.6)* or
similar come from the section of the *Enterprise Cloud Strategy Handbook* named in brackets; figures
marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells through about 180 own stores, 40 stores of the acquired Vantmoor chain
and 62 franchise stores, a web shop, a mobile app and a marketplace, in nine European countries. It
employs about 7,200 people and runs about 150 applications, 23 of which support its six important
business services *(handbook A.1)*.

Its infrastructure grew over twenty years. In 2025 it ran an owned primary data centre and a
colocation secondary site, about 35% of its workloads in one public cloud, and one analytics platform
with a second provider. The 220 stores had their own small racks, linked by private circuits
*(handbook 1.6; year assumed)*. The enterprise architecture programme had already decided to leave the
owned data centre within three years, and wave 1 of that exit ran from April to October 2025, as the
enterprise architecture cases record *(handbook 1.6; months assumed)*.

In September 2025 the CIO asked the chief architect and the head of cloud platform for an
infrastructure strategy within ten weeks, before the budget cycle *(handbook 1.6; month assumed)*.

## 2. Business context and drivers

- **Three business goals.** Double online sales, compete on delivery reliability and stock
  availability, and cut IT cost per order by a fifth *(handbook 1.2)*.
- **A regulation.** As an important entity under NIS2, as the operator of an online marketplace, the retailer
  needs business continuity and disaster recovery. The board set an impact tolerance for each
  important business service: 4 hours for online ordering, 2 hours for store sales *(handbook 1.6, 5.6)*.
- **Contract dates.** The primary data centre lease needs 18 months' notice and ends in 2028; the
  cloud commitment renews in 2026; the store circuits contract ends at the end of 2027 *(handbook 1.6,
  2.2; years assumed)*.
- **Stores must sell offline.** Stores keep selling for 2 hours without the network
  *(handbook 8.1)*.

## 3. Current state

| Area | September 2025 |
| --- | --- |
| Estate | About 1,900 instances: 980 virtual machines and 210 physical servers in the primary data centre, 450 cloud instances, 260 store servers *(handbook 2.1)* |
| Spend | About EUR 41 million a year without staff: data centres and hosting 15, public cloud 11, network and telecom 9, workplace and store devices 6 *(handbook 1.6)* |
| Cloud | About 35% of workloads with one provider; the online division's analytics with a second *(handbook 3.1)* |
| Applications | 41 customer-facing, 23 core, 19 data and analytics, 12 store and warehouse, 55 internal *(handbook 5.3)* |
| Governance | An infrastructure design authority created in 2025, meeting every Tuesday *(handbook 1.5; year assumed)* |
| A first draft | A 60-page document listing preferred instance types, read by nobody outside infrastructure *(handbook 1.1)* |

## 4. The problem

*What should the infrastructure strategy decide, in a form that the board approves and teams apply,
and where should each of the 150 applications run?* The first draft showed the trap: a long
document of product choices settles nothing. The second trap came later: a placement rule that reads
well can still send a store function to a place it cannot reach when the network fails.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| A strategy people read | Main text | Four to six pages *(handbook 1.4)* |
| Approved before the budget | Board approval | January 2026 meeting *(handbook 1.6; month assumed)* |
| Every application placed | Applications with a target place and reason | 150 of 150 *(handbook 5.6)* |
| Public cloud share | Workloads in public cloud | About 75% by the end of 2028 *(handbook 1.6)* |
| Few exceptions | Placement exceptions open | Each with owner, reason and expiry *(handbook 5.5)* |

## 6. Scope

**In scope:** the five core decisions, the principles, the target state and roadmap, the placement
policy and the placement of the 150 applications.

**Out of scope:** the provider selection and the commitment (the provider case), the data centre
exit plan (the data centre case), the store network (the store network case), the detailed migration
waves.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| CIO | A strategy the board funds | Owns the strategy (A) |
| Chief architect | Decisions that hold for three years | Writes it with the head of cloud platform (R) |
| Head of cloud platform | A target the platform can deliver | Co-author (R) |
| Network lead | Stores, hubs and links in the target | Co-author (R) |
| Deputy chief information security officer | Risk appetite on concentration and sovereignty | Co-author (R) |
| Infrastructure design authority | Applying the strategy every week | Approves exceptions within its mandate (A) |
| Head of store operations | Stores that keep selling | Consulted on store placement (C) |
| Application owners | Their application's place | Answer the placement tests (R) |
| Board | Risk accepted and investment | Approves the strategy (A) |

## 8. Requirements

1. Principles that settle the recurring choices, with implications teams must act on.
2. A roadmap from the current estate to the year-3 target, anchored on contract dates.
3. A decision on where systems that serve a site's operation run, and how autonomy is tested.

## 9. Constraints

- Ten weeks, before the budget cycle *(handbook 1.6)*.
- The data centre exit within three years, already decided *(handbook 1.6)*.
- The second provider's analytics contract runs until 2027 *(handbook 3.3; year assumed)*.

## 10. Assumptions and open questions

The calendar, the wording of the principles, the work packages and their owners, and the five
exceptions left after the edge principle are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. The **infrastructure principles**.
2. The **infrastructure roadmap** for 2026 to 2028.
3. A **decision record** on systems that serve a site's operation.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Infrastructure principles | Requirement 1 |
| Infrastructure roadmap | Requirement 2 |
| Decision record | Requirement 3 |

## Trade-offs accepted

- Concentration on one primary provider, accepted by the board with tested exit plans for important
  services *(handbook 1.6)*.
- Colocation kept, but only for systems with a retirement date *(handbook 1.6)*.
- A policy default for most applications instead of a full assessment of each; the design authority
  reviews only exceptions and core systems *(handbook 5.6)*.

## What happened

- **A gap found in review.** In November 2025 the design authority found that "cloud by default"
  would push nine store systems into the cloud. The group added an edge principle, and the store
  exceptions disappeared *(handbook 1.6; month assumed)*.
- **Approved in January.** The board approved four pages, one target diagram and three appendices in
  its January 2026 meeting *(handbook 1.6)*.
- **Label printing in a pilot store.** In June 2026 a WAN outage in a pilot store stopped label
  printing during a price change for three hours. The price-label application had been placed in
  the cloud because its owner answered the autonomy test for the application as a whole. The test now
  asks about each function *(handbook 5.6; month assumed)*.

## Provenance

The facts come from Sections 1.1 to 1.6, 2.1, 2.2, 3.1, 3.3, 5.3, 5.5, 5.6 and 8.1 of the *Enterprise
Cloud Strategy Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Retiring the ERP and leaving the data centre](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/erp-datacentre-exit/index.html)
- *Enterprise architecture cases*: [Rationalizing the application and technology estate](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/portfolio-rationalization/index.html)
- *Security architecture cases*: [Security guardrails for the second cloud migration wave](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cloud-wave-guardrails/index.html)
- *Cloud and network architecture cases*: [The infrastructure design of the new order platform, and a sign-in that lived in one region](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/order-platform-design/index.html)
