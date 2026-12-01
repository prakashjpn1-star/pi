# Data artifacts and lifecycle

The version 1 build document contains workspace_id, targets and actions. Each action has id, kind, ordered inputs, declared outputs, parameters, allowed_environment and dependency action IDs. Paths are relative to the workspace and normalized before validation. Reject absolute paths, path traversal, symlinks, duplicate output ownership and output paths that overlap input paths. Source files are read from an immutable build snapshot.

The action key hashes the engine contract version, action kind and implementation version, canonical parameters, ordered input path and content digests, selected environment values and the dependency output digests. Source modification time is never sufficient. A dynamic include is a real input; changing, removing or adding an included file changes the key or produces a missing-input error.

The run manifest contains run_id, graph_digest, snapshot_digest, requested targets, action keys, artifact digests, state and rebuild explanations. An artifact manifest lists normalized paths, lengths and SHA-256 digests. Proposed CLI contracts are forgeweave validate, plan, build, explain, verify and gc. Each command accepts JSON input or returns a JSON report through an explicit flag.

```mermaid
erDiagram
    SOURCE_SNAPSHOT ||--o{ SOURCE_FILE : contains
    ACTION ||--o{ DEPENDENCY : requires
    ACTION_KEY ||--o| ARTIFACT : identifies
    RUN ||--o{ ACTION_RESULT : explains
    ARTIFACT ||--o{ ARTIFACT_FILE : verifies
    PUBLICATION_OWNER ||--|| ACTION_KEY : fences
```

Formats and [JSON Schemas](../schemas/README.md) define proposed structures. Metadata is canonical UTF-8 JSON; wide integers/rationals use decimal strings. Validation checks identity, version, references and semantic bounds before selection.

## Publication and retained state

Construct candidate files in a controlled staging directory, complete and verify manifest hashes/lengths, flush data and directory metadata where supported, then atomically select one complete generation. Readers pin selected immutable artifacts. Failed/cancelled jobs preserve the previous selection and expose their actual status.

Pin-aware cleanup follows selected manifests and active runs. Reports and counterexamples are separate from regenerable templates. A checksum proves byte identity, not semantic correctness or universal hardware durability.
