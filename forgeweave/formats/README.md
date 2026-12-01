# Build snapshots keys and artifacts

Input bindings distinguish source paths from immutable producer action/output references. Normalise POSIX relative paths, reject symlinks/traversal and reject output ownership conflicts or source overwrites. COPY has one input/output; CONCAT consumes input order with explicit separator (default empty); TEMPLATE has one root text input/output and literal {{include "relative-path"}} expansion. Semantic validation enforces kind-specific arity.

Source snapshot bytes and declared environment values are frozen before keying. Dynamic includes resolve relative to the including file and share path/cycle checks. Action-key encoding is a versioned canonical JSON tuple containing ordered input path/content, implementation/kind, parameters, selected environment and dependency-output digests. SHA-256 yields identity; mtime does not.

Artifact selection uses one action-key owner token and a serialised compare/select gate. Files, lengths and hashes are verified before reuse. A run selection references verified target artifacts only. PENDING/READY/RUNNING/SUCCEEDED/FAILED/CANCELLED/BLOCKED are action states; overall success still requires all targets.

GC roots are selected manifests and active pins/runs. Stable key explanations compare every changed category. Runtime fixtures/caches/locks are not supplied by these example JSON files.
