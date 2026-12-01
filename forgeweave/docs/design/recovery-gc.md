# Interrupted builds reader pins and garbage collection

Cancellation cannot select a partial target set as a complete build. GC traces selected/active roots, not last-access timestamps; a stale temporary directory is not automatically safe if its owner is alive.

```mermaid
flowchart TD
    N0["On restart verify completed artifacts and mark unfinished actions interrupted."] --> N1
    N1["Recompute readiness/keys against the same frozen snapshot before retry."] --> N2
    N2["Pin selected manifests and all active-run artifacts."] --> N3
    N3["Collect only unreachable unpinned artifacts and abandoned staging without a live owner."]
```

## Operation

1. On restart verify completed artifacts and mark unfinished actions interrupted.
2. Recompute readiness/keys against the same frozen snapshot before retry.
3. Pin selected manifests and all active-run artifacts.
4. Collect only unreachable unpinned artifacts and abandoned staging without a live owner.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| FW08 | After process termination, retain completed artifacts and mark unfinished actions interrupted. Retrying recomputes readiness and keys; it does not trust a leftover success marker without an artifact. | FW-A05 |
| FW10 | Garbage collection starts from selected manifests and active runs. It must not remove pinned artifacts; interrupted temporary files can be collected only when no live owner exists. | FW-A05, FW-A07 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.
