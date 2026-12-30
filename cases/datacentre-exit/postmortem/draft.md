---
title: "Incident Postmortem: The Store Backups in Hall A"
subtitle: "A shared service classed by where it ran, found in month 26 of a thirty-month exit"
doc_type: "postmortem"
incident_id: "INF-2028-07"
service: "Backup of store servers"
severity: "sev3"
status: "final"
authors:
  - "Head of infrastructure"
  - "Store technology lead"
  - "Migration programme lead"
date: "2028-07-07"
started: "2028-02-12T22:00:00+01:00"
detected: "2028-02-13T07:40:00+01:00"
mitigated: "2028-02-13T10:30:00+01:00"
resolved: "2028-04-14T18:00:00+02:00"
language: "en"
diagram_style: classic
data:
  timeline: "data/timeline.csv"
  actions: "data/actions.csv"
document_control:
  version: "1.0.0"
  status: "Final"
  owner: "Head of infrastructure"
  reviewers:
    - "Head of cloud platform"
    - "Managed service provider for stores"
    - "Deputy chief information security officer"
  approvers:
    - "CIO"
---

# Summary {#sec-summary}

On Saturday night, 12 February 2028, month 26 of the data centre exit, a rehearsal powered down a rack row in hall A. That night's backups, due at 02:00, failed for **about 60 stores** still running their old store servers. The row held the media servers of the backup system for store servers. The exit inventory listed that system among the facility's 34 network and shared services, located in hall A. It was classed as a data centre backup with no owner, due to be switched off with the hall [@dcx-handbook-6-6] [@dcx-assumptions].

The row was powered back the same morning, the backups reran and no store had needed a restore. Moving the system required a new design: store backups went to an immutable vault in the cloud. The work took two months and used the whole buffer of the exit [@dcx-handbook-6-6]. The building was still handed over in month 30.

<!-- postmortem-metrics -->

Mitigation is recorded when the backups reran, resolution when every store backed up to the vault.

<!-- standards -->

This review names roles and never people.

# Impact {#sec-impact}

- **One night without store backups.** About 60 stores missed one nightly backup. No store server failed that night, so no data was lost [@dcx-assumptions].
- **The exit date at risk.** Without the find, the system would have been switched off with hall A. Stores not yet on the kit would have lost their backups in May 2028, with nobody alerted, until the first store needed a restore [@dcx-handbook-6-6].
- **The buffer gone.** The two months of the new design were the programme's last two months of slack. Any other surprise in hall A would have moved the handover [@dcx-handbook-6-6].

# Contributing Factors {#sec-contributing_factors}

| Factor | What the plan assumed | What was true |
| :--- | :--- | :--- |
| Classification | A system running in the data centre serves the data centre | It served the stores; it had been classed as a data centre system, not a store system [@dcx-handbook-6-6] |
| Ownership | Every shared service has an owner by month 0 | The backup system had none in the inventory [@dcx-handbook-6-6] |
| Discovery | 60 days of flows show every dependency | Flows were collected in the two halls of virtual machines, B and C; the shared services of hall A were not in scope [@dcx-handbook-2-3] [@dcx-assumptions] |
| Store kit | The kit rollout retires the old store servers, and their backups with them | The kit keeps no local backups and restores from the centre; about 60 stores still ran old servers in month 26, and nobody owned their backups for the months in between [@dcx-handbook-8-6] [@dcx-assumptions] |
| Known difficulty | The backup system for stores is hard to move | The exit plan named it among the hardest shared services, but its target still read "switched off with the hall" [@dcx-handbook-6-3] [@dcx-assumptions] |

: Factors and the information available {#tbl-factors}

```diagram
type: dataflow
id: fig-backups
orientation: portrait
title: "Store backups before and after month 26"
alt: "Before: store servers not yet replaced by the kit send nightly backups over the WAN to the backup system in hall A, listed as a data centre system without an owner. After: they send backups to the immutable recovery vault in the cloud, owned by store technology, with a quarterly restore test."
elements:
  - {id: stores, kind: external, label: "About 60 stores: old servers", at: [0, 1]}
  - {id: old, kind: store, label: "D1 Backup system, hall A", at: [1, 0]}
  - {id: job, kind: process, label: "1. Nightly backup", at: [1, 1]}
  - {id: vault, kind: store, label: "D2 Recovery vault", at: [1, 2]}
  - {id: test, kind: process, label: "2. Quarterly restore test", at: [2, 2]}
  - {id: owner, kind: external, label: "Store technology", at: [2, 1]}
relations:
  - {from: stores, to: job, label: "Local data"}
  - {from: job, to: old, label: "Until April 2028"}
  - {from: job, to: vault, label: "From April 2028"}
  - {from: vault, to: test, label: "Sample of stores"}
  - {from: test, to: owner, label: "Test report"}
```

# Root Causes {#sec-root_causes}

**A known difficulty never reached the target.** The inventory's list of hard shared services named the store backup system, but its target column was filled by hall: a system in hall A was "switched off with the hall". No review compared the two columns, and nobody asked which sites the system served [@dcx-handbook-6-3] [@dcx-handbook-6-6].

**An owner was missing where it mattered most.** Applications had owners who asked when they moved. The backup system had none, so nobody asked about it until a rehearsal switched it off [@dcx-handbook-6-6].

**Discovery stopped at the halls of applications.** The 60 days of flows that found 214 hidden dependencies were collected where the virtual machines ran. Hall A's shared services and network hub were treated as known [@dcx-handbook-2-3] [@dcx-assumptions].

# Trigger {#sec-trigger}

A planned rehearsal powered down the rack row of the backup media servers on Saturday night, 12 February 2028, as part of emptying hall A [@dcx-assumptions].

# Resolution {#sec-resolution}

The duty engineer powered the row back at 09:15 on Sunday, and the backups of those stores reran by 10:30 [@dcx-assumptions]. On 15 February the design authority moved store backups into the immutable recovery vault, which already held the important services' copies in a separate cloud organization [@dcx-handbook-19-3]. The first 12 stores backed up to it on 10 March; all of them did by 14 April, month 28, when the old system was switched off [@dcx-handbook-6-6] [@dcx-assumptions].

# Detection {#sec-detection}

The managed service provider's morning report found the failed backups, about six hours after they failed. There was no alert on a store missing its nightly backup; the report was read at the start of the working day [@dcx-assumptions]. A failure in May, after the switch-off, would have produced no report at all, because the system reporting it would have been gone.

# Action Items {#sec-action_items}

<!-- postmortem-actions -->

# Lessons Learned {#sec-lessons_learned}

## What went well {#sec-went_well}

- The rehearsal programme existed. A power-down months before the handover is how the dependency showed while there was still time.
- The store technology lead and the hall A duty engineer had the system back within three hours.
- The vault for important services was already in place, so the new design reused its controls [@dcx-handbook-19-3].

## What went wrong {#sec-went_wrong}

- A shared service known to be hard to move kept a target of "switched off with the hall" [@dcx-handbook-6-3].
- The kit rollout was treated as the end of the old store servers, and their backups had no owner for the months before each store was converted [@dcx-assumptions].

## Where we got lucky {#sec-got_lucky}

- No store needed a restore that night.
- The rehearsal fell in month 26 and not in month 29.

# Timeline {#sec-timeline}

<!-- postmortem-timeline -->

# Supporting Information {#sec-supporting_information}

The closing report of the exit, due in July, is expected to recommend inventorying shared services in the first month of any future exit, with their owners and the sites they serve [@dcx-handbook-6-6]. Facility costs of about 6.8 million euros a year stopped at the handover, against about 0.9 million euros more for colocation [@dcx-handbook-6-6].
