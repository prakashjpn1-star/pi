# Schema catalog

Draft-2020-12 JSON Schemas define proposed version 1 shapes. Runtime semantic checks remain mandatory; JSON shape alone cannot prove a DAG, NULL semantics, live score, solver proof, exact geometry, page coverage, packet causality or valid SSA.

| Schema | Purpose |
| --- | --- |
| [artifact-manifest.schema.json](artifact-manifest.schema.json) | Complete immutable artifact manifest |
| [run-report.schema.json](run-report.schema.json) | Run provenance and honest execution outcome |
| [model.schema.json](model.schema.json) | Exact finite-domain model |
| [solve.schema.json](solve.schema.json) | Deterministic bounded solve |
| [proof-result.schema.json](proof-result.schema.json) | Proof-aware semantic result |

Validate duplicate keys, exact integer/rational ranges, decoded/canonical bytes, referenced IDs and configured limits in the importer. Proposed array/string maxima are initial design defaults, not measured capacity. Unknown versions fail before selection. The [formats](../formats/README.md) define semantic and artifact rules.

Reports separate framework run status from domain status, for example COMPLETE plus UNSAT only after a valid completed proof, or LIMIT with a feasible incumbent. No template implies a runtime pass. Authority/control keys belong in protected headers/session context where relevant, never arbitrary file paths or URLs.

- [Expected solve](expected-solve.schema.json): hand-derived fixture expectation, separate from an executed solver report.
