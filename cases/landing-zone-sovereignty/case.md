---
title: A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty
summary: The retailer rebuilds its landing zone in code as a product, vends non-production accounts in under an hour, learns from one policy release that broke batch jobs in 14 accounts to stage every release, and answers its board's question on foreign access and continuity with levels per workload, keys it holds itself for five workloads, and a risk it accepts knowingly.
source:
  title: Enterprise Cloud Strategy Handbook
  url: https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch16-landing-zones-identity-and-guardrails.qmd
  section: "16.6, 16.4, 17.5, 17.6"
---
# A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty

This is the brief the cloud foundation team and the chief architect work from. Facts marked
*(handbook 16.6)* or similar come from the section of the *Enterprise Cloud Strategy Handbook* named in
brackets; figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs 220 stores, 4 warehouses and an online shop in nine countries. About 75 %
of its workloads are heading to one hyperscaler, its primary provider *(handbook 3.6, 17.6)*. At the
end of migration wave 1, in October 2025, it had 42 accounts in that cloud: the 31 built by hand, imported into code in years 1 and 2,
and 11 new ones built in code *(handbook 16.6; date assumed)*. The migration waves
would add workloads from about 100 more applications, and the second provider's analytics platform
would join the primary provider in 2027 *(handbook 16.6; year assumed)*.

The retailer is an important entity under NIS2 as the operator of an online marketplace. It is not a
financial entity, but its auditors use DORA practices as a reference for exit strategies *(handbook
17.2)*. Its pharmacy concessions in two countries hold prescription data under national health data
rules *(handbook 17.3)*.

## 2. Business context and drivers

- **Growth.** New accounts took two to three weeks to create by hand; the waves needed dozens a
  quarter *(handbook 16.5)*.
- **Uneven guardrails.** Security had defined 21 preventive policies, applied to about half of the
  accounts; 9 of the first 31 accounts sat at the root, outside any group *(handbook 16.1, 16.2)*.
- **Standing privilege.** 61 human administrators had standing access, and there were 380 long-lived
  keys, 112 unused for 90 days *(handbook 16.3)*.
- **The board's question.** In 2026, after press reports on foreign access to cloud data, the board
  asked: "Is our data safe from foreign governments, and could a foreign decision stop our
  business?" *(handbook 17.6; year assumed)*.

## 3. Current state

| Area | End of wave 1 |
| --- | --- |
| Accounts | 42 in the primary cloud *(handbook 16.6)* |
| Hierarchy | Five groups: production, non-production, sandbox, payment-related and shared; 9 accounts at the root *(handbook 16.2)* |
| Identity | Federated; 61 standing administrators *(handbook 16.3, 16.6)* |
| Guardrails | 21 preventive policies on about half of the accounts *(handbook 16.4)* |
| Vending | Manual, two to three weeks *(handbook 16.5)* |
| Versions | None: each account as it was built *(handbook 16.6)* |
| Data | Mostly customer, order, stock and supplier data; no classified data, no defence customers *(handbook 17.1)* |

## 4. The problem

*How does one landing zone serve three times as many accounts without slowing the waves or breaking
the workloads it protects, and what does the retailer tell a board that asks whether its data and its
business are safe from foreign decisions?* The trap on one side is a guardrail released to every
account at once; on the other, an answer that buys a "sovereign cloud" for everything.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Scale | Accounts under guardrails | 120 by 2028, all of them *(handbook 16.6)* |
| Speed | Time to a new account | Under an hour for non-production, one day for production *(handbook 16.5)* |
| Currency | Accounts on the current landing zone version | 95 % *(handbook 16.6)* |
| Privilege | Human long-lived keys | None *(handbook 16.3)* |
| An answer | Board paper on sovereignty | Two pages, levels, controls and accepted risk *(handbook 17.6)* |

## 6. Scope

**In scope:** the landing zone of the primary cloud (hierarchy, identity, guardrails, vending,
releases), the sovereignty assessment of all 150 workloads, the key design for sensitive data.

**Out of scope:** the network landing zone's addressing (the store network case), exit plans and
their tests (the exit case), the second provider's landing zone after the analytics move.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Cloud foundation lead | The landing zone as a product | Owns releases and the backlog (A) |
| Deputy chief information security officer | Guardrails and keys | Approves policies and key designs (A) |
| Chief architect | The sovereignty assessment | Leads it (R) |
| Data protection officer | Personal data and transfers | Co-author of the assessment (R) |
| General counsel | Foreign legal reach | Co-author; advises the board (R) |
| Board | Residual risk | Accepts it (A) |
| Application teams | Accounts that work | Consulted on releases (C) |
| Pharmacy concessions lead | Health data | Consulted on level 2 workloads (C) |

## 8. Requirements

1. Record the sovereignty and landing zone risks, with levels, controls and the risk accepted.
2. Decide how the keys of the most sensitive workloads are held.
3. Learn from the policy release that broke batch jobs.

## 9. Constraints

- Every account is vended from the landing zone; none is built by hand *(handbook 16.5)*.
- Policies are written as code and mapped to the control framework *(handbook 16.4)*.
- Pharmacy data stays in certified hosting in each country *(handbook 17.3)*.

## 10. Assumptions and open questions

The calendar, the account counts between 42 and 120, the five workloads behind the external key
manager, the likelihood and impact scores and the details of the broken release are illustrative;
`assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **risk register** for sovereignty and provider dependence.
2. An **architecture decision record** on where the keys of the most sensitive workloads are held.
3. A **postmortem** of the policy release of 2027.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Risk register | Requirement 1 |
| Architecture decision record | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- The provider's sovereign partition was rejected: it lacked two managed services the order platform
  uses and would have cost about 15 % more *(handbook 17.6)*.
- The parent company's legal reach remains; the board accepted it with controls and a yearly review
  *(handbook 17.6)*.
- The external key manager adds latency to some operations and a runbook to operate *(handbook 17.6)*.

## What happened

- **Levels, not one answer.** 128 workloads at level 0, 19 at level 1 with customer-managed keys, 3
  at level 2 for pharmacy data, none at level 3 *(handbook 17.5)*.
- **Keys the provider could be made to use.** The first key design used the provider's key service;
  counsel noted that the provider could still be compelled to use keys it operated. The five most
  sensitive workloads moved to an external key manager held by the retailer *(handbook 17.6)*.
- **One release to every account.** In 2027 a policy denying unencrypted connections to storage
  went to every account at once; batch jobs in 14 accounts failed overnight and replenishment ran two
  hours late. Releases have been staged since *(handbook 16.6; year assumed)*.
- **120 accounts.** By 2028 the landing zone served 120 accounts, all under guardrails, 95 % on the
  current version; security findings per account fell by about 70 % *(handbook 16.6)*.

## Provenance

The facts come from Sections 3.6, 16.1 to 16.6 and 17.1 to 17.6 of the *Enterprise Cloud Strategy
Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Security architecture cases*: [Security guardrails for the second cloud migration wave](https://cesarcastrocuba.github.io/docforge-security-architecture/site/cloud-wave-guardrails/index.html)
- *Data governance cases*: [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html)
- *Cloud and network architecture cases*: [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html)
- *Infrastructure engineering cases*: [Forty-eight engineers as product teams, 7,400 resources brought into code, and two accounts vended into one range](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/infrastructure-as-code/index.html)
