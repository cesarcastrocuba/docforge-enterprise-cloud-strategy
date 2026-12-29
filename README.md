# DocForge enterprise cloud strategy examples

Worked infrastructure and cloud strategy cases from the *Enterprise Cloud Strategy Handbook*, each
with the documents an infrastructure strategy team writes for it, built with
[DocForge](https://github.com/cesarcastrocuba/docforge) and its architecture pack.

Every case happens in the handbook's reference retailer, Quillmere Retail Group, the same
fictitious company as the
[enterprise architecture](https://github.com/cesarcastrocuba/docforge-enterprise-architecture),
[security architecture](https://github.com/cesarcastrocuba/docforge-security-architecture) and
[data architecture](https://github.com/cesarcastrocuba/docforge-data-architecture)
examples, so the documents of one case are the context of the next.

The library has a case site for each of its handbooks.
Architecture: [enterprise architecture](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/), [solutions architecture](https://cesarcastrocuba.github.io/docforge-solutions-architecture/) and [software architecture](https://cesarcastrocuba.github.io/docforge-software-architecture/).
Security: [security architecture](https://cesarcastrocuba.github.io/docforge-security-architecture/), [secure software delivery](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/) and [detection and response](https://cesarcastrocuba.github.io/docforge-detection-response/).
AI: [AI governance](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/), [AI systems architecture](https://cesarcastrocuba.github.io/docforge-ai-systems-architecture/) and [AI software engineering](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/).
Data: [data governance](https://cesarcastrocuba.github.io/docforge-data-governance/), [data architecture](https://cesarcastrocuba.github.io/docforge-data-architecture/) and [data engineering](https://cesarcastrocuba.github.io/docforge-data-engineering/).
Cloud and infrastructure: enterprise cloud strategy (this site) and [cloud and network architecture](https://cesarcastrocuba.github.io/docforge-cloud-network-architecture/).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

| Case | The question | Documents |
| --- | --- | --- |
| [An infrastructure strategy on four pages and a place for 150 applications](cases/infrastructure-strategy/case.md) | Where should each of 150 applications run, and which principles decide it when the strategy's authors are not in the room? | Principles, roadmap, decision record |
| [Choosing the primary provider again and a three-year commitment without lock-in](cases/provider-commitment/case.md) | Which primary cloud provider, and how much should the retailer commit to it for three years without paying for capacity it will not use? | Technology evaluation, business case, decision record |
| [Closing the primary data centre and leaving a virtualization contract](cases/datacentre-exit/case.md) | How do 150 applications and 34 shared services leave a data centre in thirty months while the virtualization licence nearly triples? | Total cost of ownership, migration plan, postmortem |
| [A new WAN for 220 stores, two colocation hubs and addresses that no longer overlap](cases/store-network/case.md) | How do 220 stores move to a new network before the old contract ends, while every hub role leaves the data centre and every site gets an address of its own? | Reference architecture, technology standards, postmortem |
| [A landing zone that grows from 42 to 120 accounts, and a two-page answer on sovereignty](cases/landing-zone-sovereignty/case.md) | How does one landing zone serve three times as many accounts without breaking workloads, and what does the board hear about foreign access and continuity? | Risk register, decision record, postmortem |
| [An exit plan the auditors accepted, and a region outage on a Saturday](cases/exit-region-outage/case.md) | Could the retailer leave its primary provider or survive the loss of its region, when the first tests say it cannot yet? | Continuity plan, postmortem, quality scenarios |

## Building

```bash
make check    # build every document of every case
make site     # build and check the whole site
```

Each case folder holds `case.md`, the brief, `assumptions.yaml`, the figures the handbook does not
give, and one folder per document named by its DocForge type. Sources cited with `[@id]` are in
[`resources/sources.yaml`](resources/sources.yaml).

## Licence

The cases and documents are licensed under CC BY-SA 4.0 ([`LICENSE`](LICENSE)); the build code under
MIT ([`LICENSE-CODE`](LICENSE-CODE)). See [`NOTICE.md`](NOTICE.md).
