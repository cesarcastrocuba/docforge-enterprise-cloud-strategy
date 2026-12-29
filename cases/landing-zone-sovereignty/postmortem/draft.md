---
title: "Incident Postmortem: A Storage Policy Released to Every Account at Once"
subtitle: "A guardrail that was right, a rollout that was not, and replenishment two hours late"
doc_type: "postmortem"
incident_id: "CF-2027-05"
service: "Nightly batch jobs behind replenishment"
severity: "sev2"
status: "final"
authors:
  - "Cloud foundation lead"
  - "Supply chain platform lead"
date: "2027-06-11"
started: "2027-05-12T01:15:00+02:00"
detected: "2027-05-12T05:10:00+02:00"
mitigated: "2027-05-12T06:20:00+02:00"
resolved: "2027-06-04T17:00:00+02:00"
language: "en"
diagram_style: outline
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Cloud foundation lead"
  reviewers:
    - "Deputy chief information security officer"
    - "Head of supply chain systems"
  approvers:
    - "Head of cloud platform"
---

# Summary {#sec-summary}

On Tuesday evening, 11 May 2027, landing zone release 2027.2 went to every account at once [@lzs-handbook-16-6] [@lzs-assumptions]. One of its changes was a preventive policy denying unencrypted connections to storage. That night, batch jobs in **14 accounts** still used an old storage client, could not write their results and failed. Replenishment ran **two hours late** [@lzs-handbook-16-6].

The policy was switched to detective mode for those accounts at 05:45, and the jobs reran by 06:20 [@lzs-assumptions]. Releases have been staged since: sandbox and non-production first, production a week later, and every new preventive policy runs in detective mode before it prevents [@lzs-handbook-16-6].

<!-- postmortem-metrics -->

Mitigation is recorded when the batch jobs reran, resolution when the policy was preventive again in all accounts.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

- **Replenishment two hours late.** Stock positions reached the replenishment system late, and orders to suppliers left two hours later than usual. No store ran out because of it [@lzs-handbook-16-6] [@lzs-assumptions].
- **Fourteen accounts.** The failed jobs sat in 14 of 88 accounts, all of them run by the supply chain platform and its partners [@lzs-handbook-16-6] [@lzs-assumptions].
- **Trust in the landing zone.** Application teams asked to opt out of releases; the foundation team answered with staging, not exceptions [@lzs-assumptions].

# Contributing Factors {#sec-contributing_factors}

| Factor | What the release assumed | What was true |
| :--- | :--- | :--- |
| Rollout | A release that passes in sandbox is safe everywhere | It went to all accounts at once, production included [@lzs-handbook-16-6] |
| Mode | A policy that matches the standard can prevent at once | No detective run showed which workloads would break [@lzs-handbook-16-4] |
| Clients | All storage clients use encrypted connections | Batch jobs in 14 accounts used an old client [@lzs-handbook-16-6] |
| Notice | Release notes reach the people who run the workloads | The notes went to account contacts, not to the batch owners [@lzs-assumptions] |

: Factors and the information available {#tbl-factors}

```diagram
type: dataflow
id: fig-release
orientation: portrait
title: "A landing zone release before and after May 2027"
alt: "Before: a release went from the pipeline to all accounts at once. After: a release goes to sandbox and non-production first, new preventive policies run in detective mode and send their findings to account owners, and production follows a week later."
elements:
  - {id: team, kind: external, label: "Cloud foundation", at: [0, 0]}
  - {id: ring1, kind: process, label: "1. Sandbox, non-production", at: [0, 1]}
  - {id: detect, kind: process, label: "2. Detective mode", at: [1, 1]}
  - {id: owners, kind: external, label: "Account owners", at: [1, 0]}
  - {id: ring2, kind: process, label: "3. Production, a week later", at: [2, 1]}
  - {id: state, kind: store, label: "D1 Account versions", at: [2, 0]}
relations:
  - {from: team, to: ring1, label: "Release"}
  - {from: ring1, to: detect, label: "New policies"}
  - {from: detect, to: owners, label: "Findings"}
  - {from: owners, to: ring2, label: "Fixes"}
  - {from: ring2, to: state, label: "Version per account"}
```

# Root Causes {#sec-root_causes}

**One release, one ring.** The pipeline could release to every account in 40 minutes, and nothing slowed it down. A change that was safe in the foundation team's sandbox reached production the same evening [@lzs-handbook-16-6] [@lzs-assumptions].

**Prevention without detection first.** A detective run of the same policy would have listed the 14 accounts and their unencrypted connections before anything was denied [@lzs-handbook-16-4].

# Trigger {#sec-trigger}

Release 2027.2 was applied to all accounts at 19:00 on 11 May 2027; the first batch jobs to write to storage failed at 01:15 [@lzs-assumptions].

# Resolution {#sec-resolution}

At 05:45 the cloud foundation on-call switched the policy to detective mode for the 14 accounts under an emergency change, and the jobs reran by 06:20 [@lzs-assumptions]. The supply chain platform moved its batch jobs to a current client, and on 4 June the policy was preventive again in every account [@lzs-assumptions].

# Detection {#sec-detection}

Nothing alerted on the failed jobs. The supply chain platform's on-call engineer noticed at 05:10 that stock positions had not arrived, and found the denials in the storage logs [@lzs-assumptions]. The scheduler had retried and failed twice without paging anyone.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The policy was right: unencrypted connections to storage are what the guardrail should stop [@lzs-handbook-16-4].
- Policies are code, so detective mode for 14 accounts was one reviewed change [@lzs-handbook-16-4].

## What went wrong {#sec-went_wrong}

- The release had no stages.
- The people who ran the batch jobs did not see the release notes.

## Where we got lucky {#sec-got_lucky}

- It was a Tuesday night, not the night before a peak trading weekend.
- Suppliers took the late orders without moving their deliveries.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

The landing zone is run as a product, rebuilt in code in 2026 and released quarterly; account versions are recorded so that the share of accounts on the current release is measured [@lzs-handbook-16-5] [@lzs-handbook-16-6]. Release 2027.3, due in August, will be the first staged one.
