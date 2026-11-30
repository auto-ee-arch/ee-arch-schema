# ADR 0002 — Release tags and direct replay comparison

Status — Accepted for the MVP fixture.

## Context

The repository strategy calls for a reproducible vehicle baseline, including independently owned packages, schema and toolchain identity. The approved verification approach uses protected release tags, version labels and direct comparisons.

## Decision

The `arction/v2` manifest defines package names, ownership namespaces, source paths and the exact release tag in each package's `version` field. The `arction/lock/v2` lock records those package tags and paths, the vehicle model paths and the toolchain version labels. A candidate set selects alternative release tags for specified packages. CI can also read the PR checkout as the candidate snapshot supplied by the event.

Toolchain releases, model packages and vehicle baselines use exact `v<major>.<minor>.<hotfix>` tags. The selected vehicle tag provides the manifest, vehicle models and lockfile from the same snapshot. The build verifies the toolchain's version labels against that lock and reads each package from its locked tag. Build provenance records the selected versions.

Docker runs the toolchain and its tests. Replay verification compares canonical IR and generated artifacts directly. Model inputs and releases follow their repository review workflows.

## Consequences

Replays require access to protected vehicle, package and toolchain tags. Publish and retain each release tag without moving it. Historical `v0.1.0` replay also requires the original Git history recorded in its v1 lockfile. The `v0.2.0` releases use version-based manifests and locks.
