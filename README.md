# Cloud and Network Architecture Handbook

A vendor-neutral guide to cloud, infrastructure and networks at solution level: compute, Kubernetes platforms, storage, AI infrastructure and agent sandboxes, edge, virtual and data centre networks, connectivity, load balancing, DNS, CDN and WAF, service networking, availability, disaster recovery, performance, cost, identity by design, migration, multi-cloud and documentation.

## Overview

- Contributor rules: [`AGENTS.md`](AGENTS.md).
- Licensing and attribution: [`NOTICE.md`](NOTICE.md).
- Canonical manuscript sources live under `manuscript/`.

## Development and checks

Install the pinned toolkit in a local virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install -r requirements.txt
make check
```

`make check` validates the book descriptor, reading order, and cross-references.
`make full` additionally renders and verifies all editions locally.
