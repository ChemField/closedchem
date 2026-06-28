# ClosedChem Sync Policy

## Purpose

ClosedChem exists for chemistry knitworks that need a permissioned peer network while staying compatible with the public OpenChem field.

The system must support public-to-private assimilation without accidental private-to-public leakage.

## Definitions

`OpenChem` means the public ChemField OpenChem repository and any public datasets, schemas, adapters, models, or documents intentionally published there.

`ClosedChem` means a permissioned chemistry field controlled by local operators and explicit peer membership.

`Assimilation` means importing OpenChem artifacts into a ClosedChem field for local use, extension, benchmarking, annotation, or private operation.

`Closed P2P networking` means peer-to-peer communication between permissioned ClosedChem nodes.

## Hard Invariants

1. OpenChem may sync into ClosedChem.
2. ClosedChem must not sync back into OpenChem automatically.
3. Closed P2P networking must be opt-in on the local system.
4. ClosedChem peers must be explicitly admitted by local or group policy.
5. Private datasets, lab notes, process cards, measurements, credentials, and peer metadata must be treated as non-exportable unless explicitly marked public by a human.

## Allowed Flow

```text
OpenChem repository
  -> ClosedChem import cache
  -> ClosedChem private knitwork
  -> ClosedChem permissioned peers
```

## Blocked Flow

```text
ClosedChem private knitwork
  -/-> OpenChem repository
  -/-> public package registry
  -/-> public model hub
  -/-> unauthenticated peers
```

## Publishing Public Work

Publishing from ClosedChem to OpenChem is not a sync operation. It is a separate human action.

A publish flow must:

1. Produce a public-safe artifact.
2. Strip private fields and peer metadata.
3. Require human confirmation.
4. Create a normal public contribution, such as a pull request to OpenChem.

## Default Node Mode

ClosedChem nodes should default to:

```text
closed_p2p.enabled = false
sync.export_to_openchem = false
sync.import_openchem = true
```

This means a fresh node can import OpenChem, but it cannot join a closed P2P field or export private material until configured by the operator.

## Operator Opt-In

A valid opt-in should include:

- local config enabling closed P2P networking,
- an explicit peer allowlist or membership provider,
- a transport policy,
- an export-block policy,
- a human-readable acknowledgement that this system is joining a permissioned ClosedChem field.

## Security Boundary

ClosedChem is permissioned, not automatically safe. Operators remain responsible for credentials, lab safety, data classification, legal requirements, and experimental validation.
