# Incident Postmortem: The Store Backups in Hall A

*A shared service classed by where it ran, found in month 26 of a thirty-month exit*

2028-07-07
<a id="sec-summary"></a>

# Summary

On Saturday night, 12 February 2028, month 26 of the data centre exit, a rehearsal powered down a rack row in hall A. That night's backups, due at 02:00, failed for **about 60 stores** still running their old store servers. The row held the media servers of the backup system for store servers. The exit inventory listed that system among the facility's 34 network and shared services, located in hall A. It was classed as a data centre backup with no owner, due to be switched off with the hall [1] [2].

The row was powered back the same morning, the backups reran and no store had needed a restore. Moving the system required a new design: store backups went to an immutable vault in the cloud. The work took two months and used the whole buffer of the exit [1]. The building was still handed over in month 30.

<a id="tbl-postmortem-metrics"></a>**Table 1.** Incident metrics

| Metric | Interval | Duration |
| :--- | :--- | ---: |
| Time to detect | Started → Detected | 9h 40m |
| Time to mitigate | Detected → Mitigated | 2h 50m |
| Time to resolve | Mitigated → Resolved | 61d 6h 30m |
| Total duration | Started → Resolved | 61d 19h |
| Impact duration | Started → Mitigated | 12h 30m |

Mitigation is recorded when the backups reran, resolution when every store backed up to the vault.

This document follows [Google SRE book, chapter 15 and appendix D](https://sre.google/sre-book/postmortem-culture/) and [The Site Reliability Workbook, chapter 10](https://sre.google/workbook/postmortem-culture/). It is aligned with their structure and vocabulary; it is not a certification of conformance.

This review names roles and never people.

<a id="sec-impact"></a>

# Impact

- **One night without store backups.** About 60 stores missed one nightly backup. No store server failed that night, so no data was lost [2].
- **The exit date at risk.** Without the find, the system would have been switched off with hall A. Stores not yet on the kit would have lost their backups in May 2028, with nobody alerted, until the first store needed a restore [1].
- **The buffer gone.** The two months of the new design were the programme's last two months of slack. Any other surprise in hall A would have moved the handover [1].

<a id="sec-contributing_factors"></a>

# Contributing Factors

<a id="tbl-factors"></a>**Table 2.** Factors and the information available

| Factor | What the plan assumed | What was true |
| :--- | :--- | :--- |
| Classification | A system running in the data centre serves the data centre | It served the stores; it had been classed as a data centre system, not a store system [1] |
| Ownership | Every shared service has an owner by month 0 | The backup system had none in the inventory [1] |
| Discovery | 60 days of flows show every dependency | Flows were collected in the two halls of virtual machines, B and C; the shared services of hall A were not in scope [3] [2] |
| Store kit | The kit rollout retires the old store servers, and their backups with them | The kit keeps no local backups and restores from the centre; about 60 stores still ran old servers in month 26, and nobody owned their backups for the months in between [4] [2] |
| Known difficulty | The backup system for stores is hard to move | The exit plan named it among the hardest shared services, but its target still read "switched off with the hall" [5] [2] |

<a id="fig-backups"></a>

![Before: store servers not yet replaced by the kit send nightly backups over the WAN to the backup system in hall A, listed as a data centre system without an owner. After: they send backups to the immutable recovery vault in the cloud, owned by store technology, with a quarterly restore test.](draft_files/diagram-1.svg)

Figure 1. Data flow diagram: Store backups before and after month 26

<a id="sec-root_causes"></a>

# Root Causes

**A known difficulty never reached the target.** The inventory's list of hard shared services named the store backup system, but its target column was filled by hall: a system in hall A was "switched off with the hall". No review compared the two columns, and nobody asked which sites the system served [5] [1].

**An owner was missing where it mattered most.** Applications had owners who asked when they moved. The backup system had none, so nobody asked about it until a rehearsal switched it off [1].

**Discovery stopped at the halls of applications.** The 60 days of flows that found 214 hidden dependencies were collected where the virtual machines ran. Hall A's shared services and network hub were treated as known [3] [2].

<a id="sec-trigger"></a>

# Trigger

A planned rehearsal powered down the rack row of the backup media servers on Saturday night, 12 February 2028, as part of emptying hall A [2].

<a id="sec-resolution"></a>

# Resolution

The duty engineer powered the row back at 09:15 on Sunday, and the backups of those stores reran by 10:30 [2]. On 15 February the design authority moved store backups into the immutable recovery vault, which already held the important services' copies in a separate cloud organization [6]. The first 12 stores backed up to it on 10 March; all of them did by 14 April, month 28, when the old system was switched off [1] [2].

<a id="sec-detection"></a>

# Detection

The managed service provider's morning report found the failed backups, about six hours after they failed. There was no alert on a store missing its nightly backup; the report was read at the start of the working day [2]. A failure in May, after the switch-off, would have produced no report at all, because the system reporting it would have been gone.

<a id="sec-action_items"></a>

# Action Items

<a id="tbl-postmortem-actions"></a>**Table 3.** Action items

| ID and action | Priority and type |
| :--- | :--- |
| BK-02 · Store backups run to the immutable vault in the cloud with a quarterly restore test of a sample of stores; verified by a restore test of each store as it joined the vault, 10 March to 14 April | P0 · Prevent |
| BK-03 · Collect network flows of the equipment concerned from 15 February and check them for consumers outside the building before each remaining power-down; verified by the remaining hall A rehearsals | P0 · Detect |
| BK-06 · Alert the store technology on-call when any store has no completed backup by 04:00; verified by a test with one job withheld | P0 · Detect |
| BK-01 · Classify every system by the sites and services it serves as well as by where it runs; verified by a review of the inventory's shared services | P1 · Process |
| BK-04 · Changes the managed service provider makes to store server backups are recorded in the network and site source of truth; verified by a monthly reconciliation | P2 · Process |
| BK-05 · Any future exit inventories shared services with owners and consumers in its first month; verified by the closing report's checklist | P2 · Process |

<a id="tbl-postmortem-action-owners"></a>**Table 4.** Action ownership

| ID | Owner | Due | Status | Ticket |
| :--- | :--- | :--- | :--- | :--- |
| BK-02 | Store technology lead | 2028-04-14 | Done | ST-412 |
| BK-03 | Head of infrastructure | 2028-05-31 | Done | INF-874 |
| BK-06 | Store technology lead | 2028-03-31 | Done | ST-415 |
| BK-01 | Head of infrastructure | 2028-05-31 | Done | INF-881 |
| BK-04 | Network lead | 2028-06-30 | Done | NET-233 |
| BK-05 | Chief architect | 2028-07-31 | Open | ARC-58 |

<a id="sec-lessons_learned"></a>

# Lessons Learned

<a id="sec-went_well"></a>

## What went well

- The rehearsal programme existed. A power-down months before the handover is how the dependency showed while there was still time.
- The store technology lead and the hall A duty engineer had the system back within three hours.
- The vault for important services was already in place, so the new design reused its controls [6].

<a id="sec-went_wrong"></a>

## What went wrong

- A shared service known to be hard to move kept a target of "switched off with the hall" [5].
- The kit rollout was treated as the end of the old store servers, and their backups had no owner for the months before each store was converted [2].

<a id="sec-got_lucky"></a>

## Where we got lucky

- No store needed a restore that night.
- The rehearsal fell in month 26 and not in month 29.

<a id="sec-timeline"></a>

# Timeline

<a id="tbl-postmortem-timeline"></a>**Table 5.** Incident timeline

| Offset and time | Event | Source |
| :--- | :--- | :--- |
| -18202:00 2026-01-15 12:00+01:00 | Exit inventory baseline: the backup system | in hall A |
| -8365:00 2027-03-01 09:00+01:00 | Store kit rollout to all stores starts after the 12-store pilot of 2026; kit nodes keep no local backups and restore from the centre; stores not yet converted keep their old servers | backed up by the hall A system |
| -174:00 2028-02-05 16:00+01:00 | Decommissioning ticket approved: power down the rack row holding the backup media servers in a hall A rehearsal on Saturday night | Change record |
| +0:00 22:00+01:00 | Rack row powered down for the rehearsal | Facilities log |
| +4:00 2028-02-13 02:00+01:00 | Nightly backup jobs of about 60 stores fail to reach their media servers | Backup system log |
| +9:40 2028-02-13 07:40+01:00 | The managed service provider's morning report shows failed backups in every store still on old servers; the store technology lead calls the hall A duty engineer | Service desk |
| +11:15 2028-02-13 09:15+01:00 | The row is identified and powered back; the system is found to back up every store server not yet replaced by the kit | Incident record |
| +12:30 2028-02-13 10:30+01:00 | Backup jobs rerun for all stores and complete; no store had needed a restore overnight | Backup system log |
| +60:00 2028-02-15 10:00+01:00 | Design authority: store backups move to an immutable vault in the cloud; the rehearsal programme pauses for a flow check of hall A | Design authority minutes |
| +644:00 2028-03-10 18:00+01:00 | First 12 stores back up to the vault; restore test per store passed | Store technology report |
| +1483:00 2028-04-14 17:00+01:00 | All stores still on old servers back up to the vault; the old backup system is switched off | Change record |
| +3330:00 2028-06-30 16:00+01:00 | Building handed over in month 30 | Facilities |

<a id="sec-supporting_information"></a>

# Supporting Information

The closing report of the exit, due in July, is expected to recommend inventorying shared services in the first month of any future exit, with their owners and the sites they serve [1]. Facility costs of about 6.8 million euros a year stopped at the handover, against about 0.9 million euros more for colocation [1].

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 6.6: Worked Example — Closing the Primary Data Centre*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch06-data-centre-strategy.qmd
2. DocForge enterprise cloud strategy examples (2026). *Closing the primary data centre and leaving a virtualization contract: illustrative assumptions (cases/datacentre-exit/assumptions.yaml)*.
3. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 2.3: Dependencies and Data Flows*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch02-knowing-the-infrastructure-estate.qmd
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 8.6: Worked Example — A Standard Kit for 220 Stores*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch08-edge-stores-and-workplace-infrastructure.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 6.3: Consolidation and Exit Programmes*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch06-data-centre-strategy.qmd
6. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise Cloud Strategy Handbook, Section 19.3: Ransomware and Isolated Recovery*. https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch19-infrastructure-resilience-strategy.qmd
