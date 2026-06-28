# ClosedChem

ClosedChem is the permissioned counterpart to OpenChem.

It lets labs, operators, chemistry enthusiasts, and private research groups run closed peer-to-peer chemistry knitworks on their own systems while still assimilating public OpenChem work.

## Core Rule

ClosedChem sync is one-way:

```text
OpenChem -> ClosedChem
```

ClosedChem may import, cache, transform, benchmark, and extend OpenChem materials, but ClosedChem data must not sync back into OpenChem unless a human deliberately publishes a separate public contribution.

## What ClosedChem Adds

- Permissioned peer membership.
- Explicit local opt-in before closed P2P networking is enabled.
- Private chemistry knitworks for labs, field teams, companies, cooperatives, and research circles.
- One-way assimilation from OpenChem into a closed operating field.
- Local policies for peer allowlists, encrypted transport, private datasets, and export blocks.

## Network Contract

ClosedChem does not auto-join a peer network.

An operator must explicitly opt in on their own system before closed P2P networking is active. A ClosedChem node should start in local-only mode until its config says otherwise.

See [SYNC_POLICY.md](SYNC_POLICY.md) and [closedchem.config.example.json](closedchem.config.example.json).

## Relationship To OpenChem

OpenChem is the public chemistry field.

ClosedChem is a permissioned field that can assimilate OpenChem, meaning it can ingest OpenChem datasets, adapters, models, docs, and process-card schemas into a closed network.

The reverse path is blocked by default and by design:

```text
ClosedChem -/-> OpenChem
```

## Status

This repository starts as the policy and bootstrap repository for ClosedChem. Runtime packages, node adapters, and installers can be added here as the permissioned layer matures.

## License

Apache License 2.0.
