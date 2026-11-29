# ADR 0001 — Model scope and identity for the synthetic vehicle

Status — Accepted for the MVP fixture.

## Context

The roadmap starts with a single zonal door-control fixture that exercises definitions and relationships across six repositories. The first compiler needs a shared contract for ownership, stable references and reproducible interpretation.

## Decision

Adopt the `ee-arch/v1` envelope with `apiVersion`, `kind`, `metadata` and `spec`. Use UTF-8 YAML streams and the JSON Schema Draft 2020-12 resource schema. Support the ten resource kinds in the [modeling language](../../README.md) for the fixed `demo` variant of `synthetic-zonal`.

Every element declares a stable, lowercase, dot-delimited ID and one `metadata.owner`. Its ID prefix and owner match the package namespace. References contain the complete ID and take their expected kind from the referring field. The compiler validates uniqueness, ownership and reference resolution before evaluating the semantic rules. Consumers navigate typed edges and provenance through the validated IR.

The schema repository owns the schema and the `shared` data types. Platform owns the compute targets and networks. Body and ADAS own their respective logical components and contracts. Vehicle owns the system requirements, deployments and communication mappings. Toolchain owns interpretation, verification and generation. Each model package supplies its own source records to the integrated model.

The fixture covers Ethernet, SOME/IP bindings and classic CAN with unsigned little-endian signals. It represents the cross-domain motion-status dependency as a versioned service contract. A required version accepts providers of the same major version at or above the stated minimum. The fixture carries synthetic architecture data for static tests.

## Consequences

The same valid fixture exercises structure, linking, ownership, service compatibility, resource rules, topology and artifact generation. Changes that expand the modeled vocabulary, communication profiles or compatibility rules require a corresponding schema and compiler decision.
