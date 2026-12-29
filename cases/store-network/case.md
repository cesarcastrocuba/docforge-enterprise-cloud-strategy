---
title: A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap
summary: The retailer replaces private store circuits with internet transport, cellular backup and SD-WAN, moves every hub role out of the data centre into two colocation metros, gives each acquired store its own address range, and finds in the first readdressed store that payment terminals knew their gateway by address, not by name.
source:
  title: Enterprise Cloud Strategy Handbook
  url: https://github.com/cesarcastrocuba/handbook-enterprise-cloud-strategy/blob/main/manuscript/chapters/ch11-wide-area-networking.qmd
  section: "11.6, 12.6, 13.1, 13.6, 14.6"
---
# A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap

This is the brief the network team works from. Facts marked *(handbook 11.6)* or similar come from the
section of the *Enterprise Cloud Strategy Handbook* named in brackets; figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group's network serves 220 stores, 3 warehouses, a headquarters, 9 country offices
and a call centre in nine countries. Network and telecom cost about EUR 9 million a year, of which
the store WAN is about 4.1 million *(handbook 10.1)*. In 2025 every hub role sat in the owned primary
data centre, which closes in June 2028 *(handbook 12.6; dates assumed)*.

The 180 own stores used private circuits from one carrier per country, at 20 Mbit/s, without backup;
the 40 stores of the acquired Vantmoor chain had separate contracts ending in 2026. The main contract
ends at the end of 2027, with an early exit fee of about EUR 1.2 million *(handbook 11.6; years
assumed)*. The network strategy, three pages written in eight weeks by the network lead, the chief
architect and the deputy CISO, set the direction in late 2025 *(handbook 10.6; date assumed)*.

## 2. Business context and drivers

- **A payment outage.** A five-hour carrier outage in one country stopped card payments in 31
  stores, because offline card limits were set to zero *(handbook 11.5)*.
- **Traffic through the data centre.** Store traffic to the collaboration suite went to the data centre
  and back out, adding about 40 ms; central internet links ran at 90% in peak hours *(handbook 11.3)*.
- **The exit.** Store traffic, partner links and the cloud interconnect must leave the data centre
  before month 30 *(handbook 12.6)*.
- **Migration waves.** Wave 3 moves store-facing services that need the new WAN *(handbook 9.6)*.
- **Overlapping addresses.** The acquired stores all use the same 192.168.x range, and 19 of the
  first 31 cloud accounts used the provider's default range *(handbook 13.6)*.

## 3. Current state

| Area | 2025 |
| --- | --- |
| Store transport | One private circuit per store, 20 Mbit/s, no backup; nine carriers, one per country *(handbook 11.1, 14.1)* |
| Hub | Store WAN hub, internet links, VPN concentrators, 14 partner links and one 1 Gbit/s interconnect, all in the data centre *(handbook 12.6)* |
| Second cloud | Online analytics over internet tunnels *(handbook 12.6)* |
| Remote access | 2,100 remote users and about 300 partner accounts on VPN *(handbook 12.5)* |
| Addressing | Own stores on 10.x ranges by country; acquired stores on one 192.168.x range with translation *(handbook 13.1, 13.6)* |
| Templates | Seven-segment site template; 38 stores, mostly acquired, off it *(handbook 13.4)* |
| Domains | About 640 with five registrars; private DNS zones per country without forwarding to the cloud *(handbook 13.3)* |
| Billing | 23 circuits still billed for closed sites and offices, about EUR 160,000 a year *(handbook 14.1)* |

## 4. The problem

*How do 220 stores move to a new network before the old contract ends, without a day of lost card
payments, while every hub role leaves the data centre and every store and cloud account gets an
address of its own?* The trap is in the devices nobody designs: a router in a back room, a payment
terminal configured years ago.

## 5. Objectives and success measures

| Objective | Measure | Target |
| --- | --- | --- |
| Off the old contract in time | Stores on the new WAN | 220 by the end of 2027, no exit fee *(handbook 11.6)* |
| Capacity | Bandwidth per store | 100 to 500 Mbit/s *(handbook 11.6)* |
| Lower cost | Store WAN cost | From about EUR 4.1 to about 2.9 million a year *(handbook 11.6)* |
| Out of the data centre | Hub roles in the data centre | None by month 28, April 2028 *(handbook 12.6)* |
| No overlaps | Overlapping internal ranges | None by the end of 2027 *(handbook 13.6)* |

## 6. Scope

**In scope:** the store and warehouse WAN, the hubs and interconnects, remote access, addressing,
naming and network standards, the carrier and provider contracts.

**Out of scope:** the store kit (an edge platform of its own), Wi-Fi redesign, the network
landing zone inside the cloud (the landing zone case).

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Network lead | One standard for every site | Owns the standards and the reference architecture (A) |
| Network architect | Addresses and source of truth | Writes the address plan (R) |
| Managed service provider | Operates the SD-WAN platform | Runs it under co-management (R) |
| Deputy chief information security officer | Encryption, inspection, payment paths | Approves security controls (A) |
| Payment card compliance lead | Payment paths and terminals | Approves payment changes (A) |
| Head of store operations | Stores that keep selling | Consulted on rollout (C) |
| Procurement | Carrier tender | Runs the three lots (R) |
| Payment terminal vendor | Terminal configuration | Pushes terminal changes (R) |

## 8. Requirements

1. A reference architecture for store sites, the WAN and the hubs.
2. Network standards for addressing, naming and site templates.
3. Learn from the first readdressed store.

## 9. Constraints

- Stores must sell for two hours without the network *(handbook 11.6)*.
- Each store changes once: readdressing happens during its WAN move *(handbook 13.6)*.
- All WAN links are encrypted, private circuits included *(handbook 12.6)*.

## 10. Assumptions and open questions

The calendar, the cause and length of the rollout delay in months, the terminal counts and the
details of the first readdressed store are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architects

1. A **reference architecture** for the store site and the WAN.
2. **Technology standards** for addressing, naming and site templates.
3. A **postmortem** of the first readdressed store.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Reference architecture | Requirement 1 |
| Technology standards | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- SD-WAN from the managed service provider's platform and security service edge from another vendor,
  to keep network and security sourcing separate *(handbook 11.4)*.
- Co-management: the provider runs the platform, the retailer owns policy, addresses and the source of
  truth *(handbook 14.2)*.
- Cellular as primary for up to four months where fibre lead times exceed 90 days *(handbook 14.6)*.

## What happened

- **Five months late.** The rollout started five months late, and wave 3 was split *(handbook 9.6,
  10.6)*.
- **Terminals with an address.** In the first readdressed store, payment terminals held the old
  gateway address. The store fell back to offline card limits for three hours, and the rollout waited
  four weeks *(handbook 13.6)*.
- **Weak signal in back rooms.** Failover tests in the first 40 stores found too little cellular signal
  in 9; external antennas cost about EUR 600 per store *(handbook 11.6)*.
- **On time after all.** All 220 stores used the new WAN by the end of 2027 with no early exit fee,
  and every hub role left the data centre by month 28 *(handbook 11.6, 12.6)*.

## Provenance

The facts come from Sections 9.6, 10.1 to 10.6, 11.1 to 11.6, 12.5, 12.6, 13.1 to 13.6, 14.1, 14.2 and
14.6 of the *Enterprise Cloud Strategy Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise architecture cases*: [Integrating an acquired retailer](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/acquisition-integration/index.html)
- *Security architecture cases*: [Day-1 security for the acquired chain](https://cesarcastrocuba.github.io/docforge-security-architecture/site/acquired-chain-day-one/index.html)
- *Security architecture cases*: [Zero trust access for store and warehouse staff](https://cesarcastrocuba.github.io/docforge-security-architecture/site/store-zero-trust/index.html)
- *Cloud and network architecture cases*: [A network for the order platform in two regions, private paths to models and an entry that moves checkout in steps](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/site/two-region-network/index.html)
- *Infrastructure engineering cases*: [Packets too large for the 5G backup, four clusters on an eBPF plugin, and a camera that took the payments at noon](https://cesarcastrocuba.github.io/docforge-infrastructure-engineering/site/store-and-cluster-networks/index.html)
