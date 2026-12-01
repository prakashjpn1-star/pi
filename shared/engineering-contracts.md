# Shared engineering and operating contracts

The required runtime baseline is a Linux desktop with Python 3.11+ and its standard library, ordinary local processes and an offline HTML/CSS/JavaScript workbench. The current repository is documentation authored on the user’s workspace; this is not evidence that the evaluation runtime was verified.

Every project has a headless library, CLI contract and browser adapter over the same application layer. No main engine is delegated to an external solver/search/compiler/geometry/layout framework. At most two worker processes, one active heavy job per project and a proposed 1 GiB engine RSS target bound the common envelope. Lower workspace budgets are enforced separately.

Version canonical UTF-8 JSON metadata and persisted artifacts. Encode integers outside JavaScript’s exact range as decimal strings. Validate unknown versions before mutation; report stable error code, explanation and field/span. Artifact selection occurs only after complete checksum/manifest validation; interrupted publication preserves the previous valid selection. Immutable readers retain pins/references through their computation.

Benchmarks use generated fixtures, frozen settings, five measured runs and median; correctness is never weakened to meet time. Record actual input/build/configuration/seed and passed/failed/not-run evidence. Independent checkers use meaningfully different code. Long jobs have bounded progress polling and clear cancellation/limit states.

All source requirements, including external programme gates, are retained in the [archive](../docs/source/requirements-extract.md). Those gates do not establish participant authorship or approval. No programme submission is performed by creating this repository.
