# Incident Postmortem: A Storage Policy Released to Every Account at Once

*A guardrail that was right, a rollout that was not, and replenishment two hours late*

2027-06-11
<a id="sec-summary"></a>

# Summary

On Tuesday evening, 11 May 2027, landing zone release 2027.2 went to every account at once [1] [2]. One of its changes was a preventive policy denying unencrypted connections to storage. That night, batch jobs in **14 accounts** still used an old storage client, could not write their results and failed. Replenishment ran **two hours late** [1].

The policy was switched to detective mode for those accounts at 05:45, and the jobs reran by 06:20 [2]. Releases have been staged since: sandbox and non-production first, production a week later, and every new preventive policy runs in detective mode before it prevents [1].

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 3h 55m |
| Time to mitigate | Detected → Mitigated | 1h 10m |
| Time to resolve | Mitigated → Resolved | 23d 10h 40m |
| Total duration | Started → Resolved | 23d 15h 45m |
| Impact duration | Started → Mitigated | 5h 5m |

Mitigation is recorded when the batch jobs reran, resolution when the policy was preventive again in all accounts.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

- **Replenishment two hours late.** Stock positions reached the replenishment system late, and orders to suppliers left two hours later than usual. No store ran out because of it [1] [2].
- **Fourteen accounts.** The failed jobs sat in 14 of 88 accounts, all of them run by the supply chain platform and its partners [1] [2].
- **Trust in the landing zone.** Application teams asked to opt out of releases; the foundation team answered with staging, not exceptions [2].

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 2.** Factors and the information available

| Factor | What the release assumed | What was true |
| :--- | :--- | :--- |
| Rollout | A release that passes in sandbox is safe everywhere | It went to all accounts at once, production included [1] |
| Mode | A policy that matches the standard can prevent at once | No detective run showed which workloads would break [3] |
| Clients | All storage clients use encrypted connections | Batch jobs in 14 accounts used an old client [1] |
| Notice | Release notes reach the people who run the workloads | The notes went to account contacts, not to the batch owners [2] |

<a id="fig-release"></a>

![Before: a release went from the pipeline to all accounts at once. After: a release goes to sandbox and non-production first, new preventive policies run in detective mode and send their findings to account owners, and production follows a week later.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: A landing zone release before and after May 2027

<a id="sec-root_causes"></a>

# Root Causes

**One release, one ring.** The pipeline could release to every account in 40 minutes, and nothing slowed it down. A change that was safe in the foundation team's sandbox reached production the same evening [1] [2].

**Prevention without detection first.** A detective run of the same policy would have listed the 14 accounts and their unencrypted connections before anything was denied [3].

<a id="sec-trigger"></a>

# Trigger

Release 2027.2 was applied to all accounts at 19:00 on 11 May 2027; the first batch jobs to write to storage failed at 01:15 [2].

<a id="sec-resolution"></a>

# Resolution

At 05:45 the cloud foundation on-call switched the policy to detective mode for the 14 accounts under an emergency change, and the jobs reran by 06:20 [2]. The supply chain platform moved its batch jobs to a current client, and on 4 June the policy was preventive again in every account [2].

<a id="sec-detection"></a>

# Detection

Nothing alerted on the failed jobs. The supply chain platform's on-call engineer noticed at 05:10 that stock positions had not arrived, and found the denials in the storage logs [2]. The scheduler had retried and failed twice without paging anyone.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 3.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| LZ-01 · Releases are staged: sandbox and non-production first, production a week later; verified by a staged dry run of the pipeline before release 2027.3 | P0 · Prevent |
| LZ-02 · Every new preventive policy runs in detective mode first, and its findings are sent to the account owners before it prevents; verified by the release checklist | P0 · Prevent |
| LZ-03 · Release notes go to account owners two weeks before production with the findings of detective mode for their accounts; verified by the next two releases | P1 · Process |
| LZ-04 · The 14 accounts' batch jobs move to a current storage client; verified by detective findings at zero | P1 · Mitigate |
| LZ-05 · An alert when a scheduled job's output is late, for the jobs behind replenishment; verified in a test | P2 · Detect |

<a id="tbl-postmortem-action-owners"></a>**Table 4.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| LZ-01 | Cloud foundation lead | 2027-06-09 | Done | CF-311 |
| LZ-02 | Deputy chief information security officer | 2027-06-30 | Done | SEC-902 |
| LZ-03 | Cloud foundation lead | 2027-08-31 | Open | CF-314 |
| LZ-04 | Supply chain platform lead | 2027-06-04 | Done | SCP-77 |
| LZ-05 | Supply chain platform lead | 2027-07-31 | Open | SCP-80 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The policy was right: unencrypted connections to storage are what the guardrail should stop [3].
- Policies are code, so detective mode for 14 accounts was one reviewed change [3].

<a id="sec-went_wrong"></a>

## What went wrong

- The release had no stages.
- The people who ran the batch jobs did not see the release notes.

<a id="sec-got_lucky"></a>

## Where we got lucky

- It was a Tuesday night, not the night before a peak trading weekend.
- Suppliers took the late orders without moving their deliveries.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 5.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -375:15 2027-04-26 10:00+02:00 | Landing zone release 2027.2 approved: 11 changes including a preventive policy denying unencrypted connections to storage; tested in the foundation team's own sandbox accounts | Release record |
| -6:15 2027-05-11 19:00+02:00 | Release 2027.2 applied to all 88 accounts by the pipeline in 40 minutes | Pipeline log |
| +0:00 01:15+02:00 | Nightly batch jobs in 14 accounts fail to write to storage; their old storage client opens unencrypted connections | Batch scheduler |
| +2:15 03:30+02:00 | Stock positions for replenishment not delivered at the usual time; the scheduler retries and fails again | Batch scheduler |
| +3:55 05:10+02:00 | The on-call engineer of the supply chain platform finds policy denials in the storage logs and calls the cloud foundation on-call | Incident record |
| +4:30 05:45+02:00 | The policy is switched to detective mode for the 14 accounts under an emergency change | Change record |
| +5:05 06:20+02:00 | Batch jobs rerun; stock positions delivered | Batch scheduler |
| +7:15 08:30+02:00 | Replenishment orders to suppliers sent two hours later than usual | Replenishment log |
| +62:45 2027-05-14 16:00+02:00 | Design authority: releases staged from release 2027.3; new preventive policies start in detective mode | Design authority minutes |
| +567:45 2027-06-04 17:00+02:00 | The 14 accounts' batch jobs on a current storage client; the policy back to preventive in all accounts | Change record |

<a id="sec-supporting_information"></a>

# Supporting Information

The landing zone is run as a product, rebuilt in code in 2026 and released quarterly; account versions are recorded so that the share of accounts on the current release is measured [4] [1]. Release 2027.3, due in August, will be the first staged one.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 16.6: Worked Example — A Landing Zone for 42 Accounts Becomes One for 120*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch16-landing-zones-identity-and-guardrails.qmd
2. DocForge enterprise cloud strategy examples (2026). *A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty: illustrative assumptions (cases/landing-zone-sovereignty/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 16.4: Guardrails and Policies at Scale*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch16-landing-zones-identity-and-guardrails.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 16.5: Account Vending and Lifecycle*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch16-landing-zones-identity-and-guardrails.qmd
