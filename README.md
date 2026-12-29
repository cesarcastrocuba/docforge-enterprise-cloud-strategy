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
Cloud and infrastructure: enterprise cloud strategy (this site).
The [library](https://cesarcastrocuba.github.io/handbooks-hub/) lists the handbooks and their cases.

## Cases

The first cases are being written on the `content/cases-v1` branch.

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
