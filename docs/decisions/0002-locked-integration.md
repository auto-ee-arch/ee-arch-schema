# ADR 0002 — Exact revisions and direct replay comparison

Status — Accepted for the MVP fixture.

## Context

The repository strategy calls for a reproducible vehicle baseline, including independently owned packages, schema and toolchain identity. The approved verification approach uses existing Git revision IDs, version labels and direct comparisons.

## Decision

The vehicle manifest defines package names, ownership namespaces, source paths and the refs used to prepare a new lock. The lock records the selected Git commit and source paths for each model package, including the schema package, plus the vehicle source revision and toolchain version labels. Locked compilation reads source data from the recorded Git objects. A candidate set deliberately selects existing alternative Git revisions for the specified packages.

Toolchain releases and vehicle baselines use exact `v<major>.<minor>.<hotfix>` tags. CI resolves the selected vehicle tag to its commit and reads the lock at that revision. The build verifies the selected toolchain's version labels against the vehicle lock. Release provenance records the toolchain tag alongside the model and vehicle source revisions.

Docker runs the toolchain and its tests. Replay verification compares canonical IR and generated artifacts directly. Test reports and build provenance retain the declared selected revisions and versions. Model inputs and releases follow their normal repository review workflows.

## Consequences

Replays require access to the Git objects recorded in the lock and a compatible toolchain environment. Retain the selected revisions on reachable repository refs and verify each coordinated candidate or final baseline before approval.
