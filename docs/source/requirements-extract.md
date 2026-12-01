# Eight Engine Projects and End to End Requirements

Prepared 1 December 2026

This collection describes eight substantial, independent software engines, each with an offline browser workbench. They extend the engineering depth of the earlier workflow, synchronization, streaming, consensus, physics and routing projects. The central work is implementing and checking an algorithmic engine, with an interface that makes its behavior inspectable.

These are AI-assisted reference concepts for technical exploration. They are not personal submission answers, approved projects or evidence of completed implementation. The saved submission rules require the idea and written answers to come from the participant. Rewording these references would not establish independent authorship. Any use in that programme must satisfy its authorship requirements and project review process.

## Concepts at a glance

| Project | Engine to build | Central correctness challenge |
| --- | --- | --- |
| ForgeWeave | Incremental build engine and artifact cache | Rebuild exactly what changed without reusing an invalid artifact |
| PrismQuery | Relational query planner and executor | Preserve SQL semantics through optimization and memory spill |
| LexiShard | Positional full text search engine | Keep ranking, phrase matches and snapshots consistent through updates |
| ConstraintHarbor | Finite domain constraint solver | Prove feasibility or infeasibility without confusing a search limit with a result |
| PlanarMosaic | Exact polygon overlay and triangulation engine | Preserve topology through intersections, holes and touching boundaries |
| PageFoundry | Document layout and pagination engine | Produce stable pages with correct tables, footnotes and cross references |
| PacketChronicle | Discrete event packet network simulator | Preserve causal ordering, queue accounting and reproducible transport behavior |
| CinderVM | Compiler, optimizer and bytecode virtual machine | Preserve program meaning across intermediate representations and optimizations |

## Shared operating requirements

The mandatory baseline is one Linux desktop, CPU execution, local disk and a loopback browser. Python 3.11 or later with its standard library is the reference implementation choice. Plain HTML, CSS and JavaScript provide the interface. The first implementation step must verify the actual interpreter and installed tools; a project must not depend on downloading missing packages. An alternative language is possible only after confirming a complete offline toolchain.

No required feature may depend on internet access, GPU, Docker, cloud accounts, paid services, sound, Windows software, a CDN, an external AI model or machine learning infrastructure. The complete core algorithm must be implemented in the project. Standard libraries may provide parsing primitives, arithmetic, storage utilities and HTTP transport; they must not supply the project's main solver, search engine, compiler, geometry engine or simulator.

All fixtures must use fictional identities and generated data. Only original or appropriately licensed material may be included. Employer work, client work, confidential code, real private data, real credentials, live production systems, biology and security projects are excluded. PacketChronicle models queueing and transport performance entirely in memory; it does not generate traffic or investigate security behavior.

The references were checked against the supplied submission guidance and the Choosing a project section of the Realistic Coding Sessions guide. Technical fit does not establish programme eligibility. Approval must precede an evaluation workspace. Personal motivation, rights to share a repository, the participant's AI usage report and submission answers remain personal responsibilities.

## Shared engineering contracts

Every project must offer a headless library, a command line interface and an offline browser workbench. The CLI names in the individual documents are proposed contracts to implement, not claims that commands already exist. The browser calls the same application layer as the CLI. Refreshing the browser must not silently restart a computation or change its input.

Version all imported documents and persisted artifacts. Use canonical UTF-8 JSON for metadata, decimal strings for integers that could exceed JavaScript's exact range, and explicit units. Unknown schema versions fail before mutation. Errors must include a stable code, an explanation and the offending field or source span. Define configured limits before accepting work; reaching a limit returns a partial or failed status explicitly.

Publish artifacts through a temporary file or directory, validate their checksums and manifest, and atomically replace the selected manifest only after all required files are complete. For durable publication, flush files and the containing directory where supported. Fault tests cover process termination at declared boundaries; they do not establish guarantees against every hardware failure. Preserve the previous valid artifact when publication fails. Concurrent readers pin an immutable artifact or revision. A cancellation must not expose a partial result as complete.

Each engine must support deterministic fixtures and a machine readable result report. Record input digest, software revision, configuration, random seed where used, outcome, counters and resource measurements. Failing generated cases must be saved with their seed. A reference checker must use a meaningfully different implementation rather than call the production path.

The workbench must provide fixture selection, validation errors, execution control, result inspection and evidence export. Long operations run in a worker process with bounded progress polling. Render imported text as text. A complete result, an interrupted run and an invalid input must have visibly different states.

## Quality targets and completion evidence

Every project has its own correctness and performance targets. All numbers in this collection are proposed acceptance targets and remain unmeasured. Run benchmarks on the actual desktop and record CPU, interpreter, available RAM, input size, five measured runs and the median. Correctness requirements must not be relaxed to meet a timing target. Record peak resident memory for the engine and distinguish it from managed workspace budgets and child processes.

The common resource envelope is at most two worker processes, one active heavy computation per project, and a target of 1 GiB peak resident memory. A lower algorithm workspace budget may apply. Reject or stop work cleanly before configured count limits are exceeded; avoid an uncontrolled allocation failure. Large fixture generation happens separately from timed engine work.

For a release, provide the source, architecture and contract documentation, original fixtures, an independent checker, automated acceptance checks, an offline launch guide, a benchmark report and known limitations. Trace each requirement ID to at least one check and each acceptance ID to saved evidence. Evidence must state passed, failed or not run. Screenshots and a plausible demonstration alone do not establish correctness.

The milestones are dependency based slices for sustained work across multiple sessions. They do not prescribe scripted conversation turns or certify working hours. Begin with understanding and contract review; advance after checking the actual result. No concept is scoped as a single feature to finish in one or two sessions.

## Release checklist for each project

A fresh offline launch works using only the documented tools and included assets.

Every mandatory functional requirement and acceptance case passes, or the release remains incomplete with failures listed.

The browser demonstrates one complete workflow and one failure or interruption workflow.

Repeated runs and restart checks preserve the stated semantic guarantees.

Independent comparisons, generated cases and resource measurements are reproducible.

The final report names limitations and does not claim production readiness from a desktop demonstration.

# ForgeWeave

## Purpose and end state

Build a local incremental build engine that turns declared source files into reusable artifacts. A developer can inspect why an action ran, why an artifact was reused and which downstream actions an edit invalidated. The hard part is maintaining a correct dependency and cache model through dynamic inputs, concurrent workers and interrupted publication.

This extends the earlier durable execution work into build correctness. The primary problem is dependency discovery and artifact validity. A complete workflow imports a fictional workspace, builds a target, edits one input, previews the impact, rebuilds affected actions and recovers after a worker is terminated.

## Scope and components

Implement a workspace importer, graph validator, dependency scanner, content digester, scheduler, built-in action runner, immutable artifact store, recovery manager and graph workbench. Required built-in actions are copy, ordered concatenation and a template renderer with literal include directives. Includes may themselves include files; a scanner must discover the transitive closure before an action key is finalized. No arbitrary shell execution is required.

The baseline supports one writable workspace, immutable source snapshots, acyclic action dependencies and up to two action workers. Remote caches, operating system sandboxing, arbitrary compiler dependency discovery and distributed execution are outside scope. A future external tool adapter must declare all inputs and its exact tool identity; it is not part of acceptance.

## Inputs and output contracts

The version 1 build document contains workspace_id, targets and actions. Each action has id, kind, ordered inputs, declared outputs, parameters, allowed_environment and dependency action IDs. Paths are relative to the workspace and normalized before validation. Reject absolute paths, path traversal, symlinks, duplicate output ownership and output paths that overlap input paths. Source files are read from an immutable build snapshot.

The action key hashes the engine contract version, action kind and implementation version, canonical parameters, ordered input path and content digests, selected environment values and the dependency output digests. Source modification time is never sufficient. A dynamic include is a real input; changing, removing or adding an included file changes the key or produces a missing-input error.

The run manifest contains run_id, graph_digest, snapshot_digest, requested targets, action keys, artifact digests, state and rebuild explanations. An artifact manifest lists normalized paths, lengths and SHA-256 digests. Proposed CLI contracts are forgeweave validate, plan, build, explain, verify and gc. Each command accepts JSON input or returns a JSON report through an explicit flag.

## Small reference example

Source a.txt contains A and b.txt contains B. Action join concatenates them in that order into joined.txt; action publish copies joined.txt into result.txt. A clean build yields AB in both outputs. An unchanged rebuild runs neither action. Replacing b.txt with C runs both actions and yields AC, even if the file length and timestamp stay unchanged.

## Functional requirements

FW01 Validate the complete reachable graph before scheduling. Return a concrete cycle path for a cycle and reject missing dependencies or source files without publishing a result.

FW02 Freeze the source snapshot before key calculation. An edit during a build belongs to the next run and must not create an artifact with mixed revisions.

FW03 Scan includes deterministically and reject include cycles with a file chain. Resolve an include relative to its including file, then apply workspace path checks.

FW04 Schedule ready actions in stable ID order. Independent work may run concurrently; a dependent action starts only after verified dependency artifacts are available.

FW05 Reuse an artifact only after validating its manifest and file digests. Corruption marks that cache entry unusable and forces rebuilding; it must never become a cache hit.

FW06 Give concurrent requests for the same action key one publication owner. Use a local lock with process identity and a unique ownership token; an old worker cannot publish after ownership changes.

FW07 Model actions as PENDING, READY, RUNNING, SUCCEEDED, FAILED, CANCELLED or BLOCKED. A failed action blocks its dependents while independent branches may finish. Overall success requires every requested target.

FW08 After process termination, retain completed artifacts and mark unfinished actions interrupted. Retrying recomputes readiness and keys; it does not trust a leftover success marker without an artifact.

FW09 Explain cache hits and misses using changed input paths, parameters, environment, implementation or dependency digests. Report all changed categories, with a stable explanation order.

FW10 Garbage collection starts from selected manifests and active runs. It must not remove pinned artifacts; interrupted temporary files can be collected only when no live owner exists.

## Workbench and operator flow

Show the dependency graph, each action's current state and an artifact file browser. Selecting an action compares its current key inputs against the previous selected run. The user can preview a change, run a build, cancel it, inspect a failure and retry from the same frozen snapshot. Large graph rendering may collapse groups but cannot hide failed descendants in the status summary.

## Acceptance and failure checks

FW-A01 On a 100-action branching fixture, a clean build produces exactly the bytes specified by an independent direct evaluator. The second build executes zero actions.

FW-A02 Mutate one leaf input without changing length or modification time. Exactly its transitive dependents execute, and unrelated artifacts keep their digests.

FW-A03 Change a nested include, parameter and declared environment value separately. Each change invalidates the affected action and reports the correct reason.

FW-A04 Edit sources while a worker is paused. The current result matches the old snapshot and the next build matches the new one.

FW-A05 Terminate a worker before artifact rename and after artifact rename but before run selection. Restart exposes a valid prior selection or a fully valid new selection, with no partial success.

FW-A06 Corrupt a cached output and submit two builds for its key. Verification rejects it and at most one owner publishes the replacement.

FW-A07 Run 200 generated DAGs of at most 40 actions against the direct evaluator. Include missing files, cycles, duplicate outputs, cancellation and stale-owner publication.

## Resource targets and milestones

Target planning 5,000 actions and 20,000 edges in under 5 seconds; a no-change plan over a 50 MiB source snapshot should take under 10 seconds, with file hashing included. Record executed actions and cache checks separately. Limit one source snapshot to 500 MiB and action output to 100 MiB by default.

Milestones are graph and path contracts; immutable snapshots and includes; clean execution and independent evaluator; keying and cache verification; concurrent ownership and recovery; impact explanations and garbage collection; browser integration and final evidence. The first demonstrable slice validates a small graph and executes one dependency chain without a cache. Completion requires the shared release checklist and all FW checks.

# PrismQuery

## Purpose and end state

Build an inspectable relational query engine with its own parser, logical planner, optimizer and physical operators. A developer loads fictional relational data, runs a query, compares alternative plans and sees where memory limits cause disk spill. The result must preserve the defined SQL semantics across every plan.

This extends the earlier data-engine work into query processing. A full workflow imports a dataset revision, validates a query, inspects its plan, executes it with a bounded workspace, compares it against an independent database and reopens the result after restart.

## Scope and components

Implement a tokenizer, parser, binder, catalog, logical plan representation, rewrite engine, cardinality estimator, physical planner, executor, spill manager and plan workbench. Required operators include scan, filter, projection, inner join, left join, grouping, sort and limit. Supply both nested-loop and hash joins, and both in-memory and external merge sort.

Support SELECT over one to four named tables, aliases, explicit joins, WHERE, GROUP BY, HAVING, ORDER BY, LIMIT and OFFSET. Aggregates are COUNT, SUM, MIN and MAX. Exclude subqueries, window functions, transactions, UPDATE, collations, arbitrary functions and distributed queries. SQLite may act as an external reference in tests; it must not execute production queries.

## Data and semantic contracts

The dataset manifest declares schema_version, dataset_id, immutable revision and tables. Each table has a name, typed columns and rows. Types are signed 64-bit INTEGER, UTF-8 TEXT and NULL. JSON import uses decimal strings for integer cells. Reject unknown columns, duplicate aliases, invalid types and out-of-range values before selecting the dataset revision.

Expressions include typed literals, column references, integer addition and subtraction, comparisons, IS NULL, AND, OR and NOT. Arithmetic overflow returns INTEGER_OVERFLOW. NULL comparisons yield UNKNOWN; filters retain only TRUE. COUNT(*) counts rows, COUNT(column) excludes NULL, SUM/MIN/MAX ignore NULL and return NULL over an empty input. A global aggregate over no rows returns one row, including COUNT zero; grouping without rows returns no groups. GROUP BY treats NULL values as one group. A left join creates one NULL-extended right side when no match exists.

TEXT uses binary UTF-8 ordering. Explicit sort defaults to NULLS LAST ascending and NULLS FIRST descending; syntax also allows NULLS FIRST or LAST. Results have bag semantics unless ordered. Ties are resolved internally by deterministic source-row lineage, but this is not part of SQL equality. Compare unordered results as multisets, including duplicate counts. Non-aggregate projected columns must appear in GROUP BY. No implicit numeric/text conversion is allowed.

Proposed CLI contracts are prismquery import, validate, explain, run and inspect-result. A result records query text, dataset revision, logical plan, selected physical plan, operator counters, typed rows and COMPLETE, CANCELLED or FAILED status.

## Small reference example

Table a contains id values 1 and 2. Table b contains (id,value) rows (1,7) and (1,8). SELECT a.id, b.value FROM a LEFT JOIN b ON a.id = b.id ORDER BY a.id, b.value returns (1,7), (1,8), (2,NULL). Adding WHERE b.value > 7 keeps only (1,8). Pushing that predicate into b without retaining its post-join effect would change the answer and is forbidden.

## Functional requirements

PQ01 Bind every reference and type-check expressions before execution. Diagnostics identify the source span and invalid name or operation.

PQ02 Produce a correct unoptimized plan as a baseline. Rewrites include predicate pushdown, projection pruning and inner-join reordering.

PQ03 Do not push a predicate across a left join if that changes NULL-extension behavior. Every rewrite records its rule and before/after plan nodes.

PQ04 Estimate table sizes and distinct counts using deterministic catalog statistics. Enumerate inner-join orders for up to four relations; explain estimated cost and selected algorithm.

PQ05 Enforce a configurable operator workspace budget. Spill hash partitions and sorted runs to disk when needed. A hot hash partition must fall back to a bounded nested-loop path rather than recurse without limit.

PQ06 Stream row batches between operators. Define cancellation checks at batch boundaries, and close files and readers on cancellation or failure.

PQ07 Pin one dataset revision for the entire query. A simultaneous import can become the next selected revision without changing the running query.

PQ08 Write a complete result artifact only after successful execution and validation. Temporary spill files must not appear as completed results after restart.

PQ09 Return actual rows read, rows emitted, estimated rows, spill bytes and elapsed time for every physical operator. Plans cannot invent timing for operations that did not execute.

PQ10 Provide configurable row, join-output, spill-disk and result-size limits. Return RESOURCE_LIMIT with the relevant counter; a truncated result is never COMPLETE.

## Workbench and operator flow

Provide a schema browser, query editor, source-span diagnostics, logical and physical plan trees and a typed result table. Highlight estimates that differ greatly from observed row counts. The user can rerun the same query with a smaller workspace, compare plans and inspect a saved result without executing the query again.

## Acceptance and failure checks

PQ-A01 Run at least 300 generated valid queries over small datasets against SQLite using a compatible subset and canonical typed comparison. Independently assert custom overflow and sort-NULL rules where SQLite differs.

PQ-A02 Hand-check fixtures for duplicate joins, NULL join keys, left joins with filters, empty global aggregates, empty groups, HAVING and limit/offset boundaries.

PQ-A03 Every enabled rewrite produces the same multiset or ordered result as the unoptimized plan across the generated corpus.

PQ-A04 Force 1 MiB operator workspace and hot-key skew. Spill and non-spill execution must return identical results without unbounded repartitioning.

PQ-A05 Cancel during merge, deny a spill write and terminate before result publication. No incomplete result is marked COMPLETE and restart removes orphan temporary files safely.

PQ-A06 Import a replacement dataset during a paused query. The query uses only the pinned revision; a new query uses the replacement.

## Resource targets and milestones

Use a 100,000-row fact table and three 1,000-row dimensions. Target under 30 seconds for a specified selective join and grouped aggregate, and under 60 seconds for external sorting of the fact table. Record row widths and selected plan. The default operator workspace is 32 MiB; peak process memory has the shared 1 GiB target. Check cancellation within one second at the supported fixture scale.

Milestones are semantic fixtures and importer; parser and binder; unoptimized executor; joins and aggregates; optimizer and cost estimates; spill and cancellation; browser plans and release comparison. The first slice handles scan, typed projection and filter. Completion requires all PQ checks and an explicit unsupported-syntax catalogue.

# LexiShard

## Purpose and end state

Build a positional full text search engine with immutable index segments, phrase queries and explainable BM25 ranking. A user searches fictional documents, inspects matched token positions, updates the corpus and compares results across index generations. Correct retrieval and ranking must survive updates, compaction and interrupted publication.

The earlier IndexTurnstile work focused on rebuild verification and cutover. This project centers on implementing the retrieval algorithms themselves: token positions, posting traversal, Boolean and phrase evaluation, corpus statistics and exact top-k selection.

## Scope and components

Implement an analyzer, document store, segment writer and reader, inverted index, query parser, posting iterators, Boolean/phrase evaluator, ranking engine, compactor and search workbench. Include a deliberately simple corpus-scan reference. Required baseline is a single logical index with at most two import workers and concurrent immutable readers.

Support required terms, AND, OR, NOT, parentheses and exact phrases. AND binds more tightly than OR; NOT is unary. Adjacent unquoted terms imply AND. A pure negative query is rejected with NEED_POSITIVE_TERM. Exclude stemming, fuzzy matching, semantic search, embeddings, ML, distributed sharding and language-specific morphology.

## Corpus and ranking contracts

A document has schema_version, doc_id, revision and body. doc_id is a stable ASCII identifier; revision is a strictly increasing positive integer. Updates replace the complete body. A repeated identical revision/body is idempotent; a repeated revision with different content returns REVISION_CONFLICT. Deletes carry a revision and create a tombstone. Older writes cannot resurrect a deleted document.

Analyzer version 1 applies Unicode NFKC, then casefold, then maximal runs of ASCII a-z and 0-9 as tokens. No stop words are removed. Other characters separate tokens. Positions count emitted tokens from zero. Highlight offsets refer to the normalized body, not the original source; the UI labels that view explicitly. Store analyzer version in every segment and reject mixed analyzer versions in a selected generation.

Postings contain term, doc_id, live revision, term frequency and increasing positions. A generation manifest identifies segments, visible document versions, tombstones, live document count N and total live token count. All query statistics come from the pinned generation. Empty documents count toward N and have length zero; average length is total tokens/N, with an explicit zero-length branch.

Use BM25 with k1=1.2 and b=0.75. For each distinct positive query term, idf=ln(1+(N-df+0.5)/(df+0.5)); its contribution is idf*tf*(k1+1)/(tf+k1*(1-b+b*length/average_length)). Empty corpora return no hits. No term contribution exists when average length is zero. Phrases constrain matching but add no bonus. Negative terms contribute no score. Sort by descending score, then ascending doc_id; return enough precision to reproduce ordering. Proposed CLI contracts are lexishard import, delete, search, explain, compact and verify.

## Small reference example

Document d1 revision 1 has body "red red blue"; d2 revision 1 has body "red blue". The phrase query "red red" matches only d1, at positions 0 and 1. Deleting d1 at revision 2 removes that hit and its contribution to live corpus statistics. Replaying d1 revision 1 cannot bring it back. A reader pinned before the delete still sees its original generation.

## Functional requirements

LS01 Validate a complete import batch before publication. An invalid item rejects the batch without selecting some updates and omitting others.

LS02 Construct sorted postings with positions and checksummed segment files. Readers validate format/version and reject damaged selected segments with INDEX_CORRUPT.

LS03 Resolve updates and tombstones before computing live document frequency, token totals and posting visibility. A superseded body must not affect a current score.

LS04 Evaluate phrase adjacency using positions. Repeated terms such as "red red" require two consecutive occurrences; matching a single position twice is invalid.

LS05 Evaluate Boolean precedence exactly and report a query error span for malformed syntax. NOT complements against all live document IDs in the pinned generation. Require at least one term under an even number of NOT operators; only such positive terms contribute scores.

LS06 Implement bounded top-k selection and compare it against full scoring/sorting. Any pruning optimization must have an admissible upper bound and separate equivalence checks.

LS07 Pin readers to one generation. Imports and compaction publish through an atomic manifest; existing readers finish against their original segments.

LS08 Compaction preserves visible documents, postings, statistics, scores and tombstones needed to prevent stale resurrection. Garbage collection honors reader pins.

LS09 Explain every hit using matching terms, tf, df, document length, generation statistics, score contributions and phrase positions.

LS10 Expose import, compaction and query limits. Cancellation leaves the prior generation selected. Queries exceeding a configured term or candidate budget return an explicit failure.

## Workbench and operator flow

Provide corpus import, generation selection, a query editor, ranked results and normalized-body highlighting. A result panel shows why a document matched and how its score was calculated. The user can update or delete a document, open a new generation and compare it with a pinned previous generation.

## Acceptance and failure checks

LS-A01 Compare Boolean sets and phrase hits for 500 generated queries against the independent corpus scan over at least 200 small generated corpora.

LS-A02 Compare scores to the stated formula within 1e-10 absolute error on small fixtures. The top-k IDs must match full sorting, including exact score ties.

LS-A03 Test empty documents, empty corpus, repeated phrase terms, punctuation, mixed case and normalization-changing characters.

LS-A04 Update and delete documents with out-of-order revisions. Verify both results and corpus statistics; compact and repeat the same assertions.

LS-A05 Pause a reader, import and compact, then resume. Its generation is unchanged, and pinned segments remain available until release.

LS-A06 Terminate segment publication and corrupt selected postings. The prior manifest remains readable after interruption; corruption produces a clear failure rather than missing hits.

## Resource targets and milestones

Generate 20,000 documents totaling about 50 MiB. Target indexing within 120 seconds and a median below 500 ms for each of 50 fixed warm-cache queries, k=20. Report query distribution, corpus statistics, index size and process memory. Cap individual documents at 1 MiB and queries at 64 terms by default.

Milestones are analyzer and corpus oracle; positional segments; Boolean and phrase evaluation; ranking and top-k; revisions and snapshot statistics; compaction and fault recovery; workbench and evidence. The first slice builds one segment and answers a term query. Completion requires all LS checks, including score preservation after compaction.

# ConstraintHarbor

## Purpose and end state

Build a finite domain constraint solver and a visual explanation workbench. A user models a fictional allocation or timetable problem, watches domain propagation, inspects search choices and understands why a model has no solution. Correctness means every reported solution satisfies the original model and every infeasibility claim follows exhaustive search or a valid proof.

This develops the algorithmic depth of the earlier routing project in a different direction. It solves combinations of constraints rather than shortest paths. A complete workflow imports a model, validates it, solves under a deterministic node budget, inspects a result or conflict explanation, changes one constraint and reruns.

## Scope and components

Implement a model parser, constraint validator, propagation queue, reversible domain store, depth-first search, branch-and-bound optimizer, conflict reducer, independent verifier and browser workbench. Required constraints are equality, inequality, all-different, integer linear <=, >= and =, and an allowed-tuples table. All-different must include matching-based feasibility checks, with a documented filtering strength.

Required examples are a fictional workshop allocation, a small Sudoku and a job-to-machine assignment. No external solver supplies the core. Exclude continuous variables, probabilistic models, learning heuristics, AI/ML, distributed search and real personal schedules.

## Model and result contracts

A version 1 model contains model_id, variables, constraints and optional objective. A variable has a unique ID and a nonempty explicit set of signed 32-bit integers. A linear constraint has integer coefficients and a constant. Intermediate arithmetic uses exact integers. Reject duplicate IDs, unknown variables, an invalid table arity and values outside declared bounds.

The objective is a single integer linear expression to minimize or maximize. A result contains model_digest, solver_version, status, assignment if available, objective value, visited nodes, propagation counters and a trace digest. SAT proves feasibility only. UNSAT requires a completed search proving no assignment. OPTIMAL requires an incumbent and a completed proof that no better solution exists. LIMIT or CANCELLED may include an incumbent but must never imply optimality or infeasibility.

Search is deterministic using minimum remaining domain size, then variable ID, then ascending values. A node is counted when a search state is entered, including the root. A fixed node budget is the reproducible limit; a wall-clock limit is optional and separately reported. Proposed CLI contracts are constraintharbor validate, solve, verify, explain-conflict and inspect-trace.

## Small reference example

Variables x, y and z each have domain {1,2}; one all-different constraint covers all three. The model is UNSAT because three variables cannot be matched to two values. Changing z to domain {1,2,3} makes it feasible. With objective minimize x+y+z, every feasible assignment uses 1, 2 and 3 and has optimum 6. LIMIT before a proof completes cannot be reported as OPTIMAL.

## Functional requirements

CH01 Propagate to a fixed point after each assignment. Each domain removal records its variable, removed value, constraint ID and current decision level.

CH02 Use a reversible trail so backtracking restores domains, propagator state and objective bounds exactly. Sibling branches cannot inherit removals from an abandoned branch.

CH03 Equality and table constraints remove unsupported values. Linear constraints perform sound bounds filtering. Stronger filtering is allowed only with independent soundness checks.

CH04 For all-different, build the variable/value bipartite graph and detect absence of a full matching. A Hall conflict can prove infeasibility even when no two domains are singleton-equal.

CH05 Search returns a satisfying assignment only after an independent full evaluation of every original constraint. A verification failure is an engine error.

CH06 Branch-and-bound maintains an incumbent and a sound optimistic objective bound. Equal objective branches may be pruned only if the output contract does not promise enumeration of all optima.

CH07 Cancellation and node limits preserve the strongest proven result. Report LIMIT with an incumbent when search is incomplete; UNSAT is forbidden after an incomplete search.

CH08 For an UNSAT model, offer a deletion-based irreducible conflict subset. Each constraint removal is checked by a complete solve. If conflict reduction hits its own limit, return PARTIAL_CONFLICT without claiming irreducibility.

CH09 Verify all imported assignments without running search. Report every violated constraint in stable ID order and missing or out-of-domain variables.

CH10 Persist bounded explanation traces and complete result manifests. Trace truncation must be declared and cannot truncate the actual search or change its outcome.

## Workbench and operator flow

Show a model editor, variable domains, current decision stack, propagation reasons and the objective history. The user can step through a saved trace without rerunning search. Display SAT, UNSAT, OPTIMAL, LIMIT and CANCELLED as different outcomes. Conflict views name the original constraints and show the assignments that violate them when available.

## Acceptance and failure checks

CH-A01 Compare feasibility and optimum against an independent Cartesian-product enumerator for 500 generated models with at most eight variables and domain size at most four.

CH-A02 Check propagation soundness by enumerating all satisfying assignments of small models. No value used by a satisfying assignment may be removed at the corresponding search state.

CH-A03 Test a Hall conflict, contradictory tables, negative coefficients, empty-support propagation and exact arithmetic beyond 64-bit intermediate range.

CH-A04 Interrupt at each of several node counts. Results must remain LIMIT or CANCELLED unless a proof already completed. A verified incumbent remains feasible.

CH-A05 Construct sibling branches that require restored values. Their results must match fresh solves with the branch decisions added as constraints.

CH-A06 For each completed irreducible conflict, the subset is UNSAT and removing any one of its constraints makes it SAT. Do not call it minimum-cardinality.

CH-A07 Terminate trace publication and restart the viewer. It reads a complete previous result or reports an interrupted run without inventing a proof.

## Resource targets and milestones

Limit the baseline to 100 variables, 100 values per domain and 1,000 constraints. Include one 40-job assignment and one timetable with 30 fictional activities. Target complete solutions for ten fixed feasible models within 30 seconds each; publish their exact sizes and optima. Harder cases may return LIMIT under a 100,000-node budget. Limit explanation storage to 50 MiB by default.

Milestones are model and exhaustive oracle; reversible domains; propagators and matching; deterministic search; objective bounds; irreducible conflict reduction; trace workbench and evidence. The first slice validates a tiny model and independently checks a supplied assignment. Completion requires all CH checks, including proof-status discipline.

# PlanarMosaic

## Purpose and end state

Build a two-dimensional polygon geometry engine that computes union, intersection, difference and exclusive-or, then triangulates the resulting regions. A user draws or imports fictional shapes, inspects their arrangement and verifies area and topology. The central challenge is handling intersections, holes and touching boundaries without numerical guesses.

This follows the mathematical ambition of ImpulseAtlas while tackling static computational geometry. The full workflow validates two polygon sets, constructs their arrangement, selects a Boolean region, reconstructs boundaries, triangulates it and exports a checked artifact.

## Scope and components

Implement exact predicates, segment intersection, an arrangement builder, a half-edge graph, region classification, boundary reconstruction, hole-aware triangulation, topology validation and an SVG workbench. Use exact rational coordinates throughout core geometry. A pairwise segment intersection algorithm is an acceptable baseline; optimization follows correctness.

Inputs are valid multipolygons with straight edges. Each ring is simple, has nonzero area and at least three distinct vertices. Holes are strictly inside their outer ring, and rings within one input may not touch or cross. Components within an input are disjoint. Boundaries from the two different operands may cross, overlap or touch. Exclude curves, arbitrary self-intersecting input rings, 3D geometry and a general CAD constraint system.

## Geometry and artifact contracts

Version 1 input contains coordinate_system="cartesian", operands A and B, operation and polygon arrays. Original coordinates are signed integers in [-1000000,1000000]. Exact intersections are reduced rationals with a positive denominator, serialized as decimal numerator and denominator strings. Adjacent duplicate vertices are removed; a repeated closing vertex is accepted and removed. Reject non-adjacent duplicates and self-intersections. Collinear intermediate vertices may be normalized without changing the region.

Outer rings are normalized counterclockwise and holes clockwise. Boolean operations use regularized area semantics: isolated points and line-only intersections do not become area polygons. Two components touching at one point may be represented as separate polygons; a self-touching ring is forbidden. Coincident edges are split at all endpoints, coalesced geometrically and labeled with source ownership and direction.

The arrangement has vertices, directed half-edges, twins and face boundary cycles. The output manifest records input digest, operation, rational polygons, triangles, exact signed areas and topology statistics. Triangles have positive orientation and rational vertices. The sum of triangle areas must equal the selected region's exact area. Proposed CLI contracts are planarmosaic validate, overlay, triangulate, verify and export-svg.

## Small reference example

A is the square with opposite corners (0,0) and (2,2). B is the square with opposite corners (1,1) and (3,3). Their intersection area is exactly 1, union area 7, A minus B area 3 and exclusive-or area 6. The triangulated area must match each result exactly, with no overlapping triangle interiors. Moving B to start at (2,2) makes the regularized intersection empty.

## Functional requirements

PM01 Compute orientation, on-segment and segment intersection using exact arithmetic. Collinear overlap returns an interval, not an arbitrary single intersection point.

PM02 Split all segments at intersections and overlap endpoints. Assign deterministic vertex IDs by exact coordinate order, independent of input ring order.

PM03 Build a consistent half-edge arrangement with twin and next relations. At each vertex, sort directions using exact orientation and half-plane rules rather than floating-point angles.

PM04 Classify area faces against both operands using a defined even-odd point-in-region rule. Points on a boundary must be handled explicitly instead of nudged by a floating epsilon.

PM05 Select faces for all four Boolean operations and cancel shared internal edges. Reconstruct outer rings and holes with correct containment and orientation.

PM06 Triangulate each selected component, including holes, using exact visibility and orientation predicates. Any added bridge must stay within the component and cannot cross another boundary.

PM07 Verify that every triangle lies in the selected region, triangle interiors are disjoint, and their union has the same boundaries and exact area. Area equality alone is insufficient.

PM08 Canonicalize output by ring orientation, least coordinate rotation and component ordering. Equivalent reordered inputs produce byte-identical canonical geometry.

PM09 Enforce limits for segments, intersection points and rational bit length before uncontrolled growth. Return GEOMETRY_LIMIT without selecting a partial result.

PM10 Preserve exact data in artifact exports. SVG uses a documented decimal display approximation and must never be treated as the exact stored geometry.

## Workbench and operator flow

Show operands, split edges, selected faces and final triangles as separate layers. Selecting an edge reveals exact endpoint fractions and source provenance. Invalid rings show the offending edge pair. The user can toggle the four operations, zoom into shared boundaries and compare exact area with the displayed approximation.

## Acceptance and failure checks

PM-A01 Check hand-derived rectangles, containment, disjoint polygons, holes, edge overlap, endpoint touch, T junctions and intersections with non-integer coordinates.

PM-A02 For 500 seeded axis-aligned integer rectangle-set pairs, compare area and coverage against an independent exact cell-decomposition oracle. Include holes produced by the operations.

PM-A03 Verify A union B equals B union A, A intersection B equals B intersection A, A difference A is empty and area(union)+area(intersection)=area(A)+area(B).

PM-A04 Repeat operations after reversing ring direction, rotating starting vertices and permuting components. Canonical output must remain identical.

PM-A05 Validate half-edge twins, closed cycles, containment and full triangle coverage for every accepted fixture. Use independent exact edge-crossing and interior-overlap checks.

PM-A06 Feed bow ties, crossing holes, enormous intersection counts and rational growth limits. Failure leaves no selected partial artifact and names the violated rule.

PM-A07 Terminate during triangulation or export publication. Reopening shows a complete previous result or an interrupted job.

## Resource targets and milestones

Target Boolean overlay plus triangulation in under 30 seconds for 400 total source edges and at most 20,000 split edges. Limit rational numerators and denominators to 4,096 bits and report peak growth. Small interactive examples of at most 40 source edges should finish within two seconds.

Milestones are input normalization and exact predicates; intersections and splitting; arrangement topology; Boolean classification; boundary reconstruction; hole-aware triangulation and independent verification; SVG inspection and evidence. The first slice validates rings and reports exact intersections. Completion requires topology and coverage checks, rather than attractive output alone.

# PageFoundry

## Purpose and end state

Build a deterministic document layout engine that paginates structured content into an inspectable page model and SVG pages. A user changes a paragraph or table and sees exactly how line breaking, footnotes and cross references alter subsequent pages. Correctness requires complete content coverage, legal page breaks and stable pagination.

This brings the state and algorithm discipline of the earlier systems projects into publishing software. The full workflow imports a fictional report, validates styles and references, computes layout, resolves page references, checks the resulting pages and exports the final artifact.

## Scope and components

Implement a document model, style resolver, bundled glyph metrics, line breaker, block layout engine, table layout, footnote allocator, pagination engine, reference resolver and page inspector. Output is an exact layout JSON plus SVG per page. It must not delegate pagination to browser print, a word processor or a PDF library.

The baseline supports Latin printable ASCII text, headings, paragraphs, explicit page breaks, fixed-size figure rectangles, tables, footnotes and page references. Use an original bundled vector glyph set with fixed advances so the engine and browser share the same metrics without external fonts. Exclude complex-script shaping, floating objects, automatic hyphenation, nested tables, arbitrary HTML/CSS and full DOCX compatibility.

## Input and layout contracts

Version 1 input contains document_id, page geometry, named styles and ordered blocks with stable IDs. Use integer layout units, 1/100 of a point. Styles define font size, line spacing, margins, text alignment and paragraph controls. All metrics and break calculations use integer units. Source text offsets are code-point offsets in the supported ASCII subset.

Each output page contains numbered content boxes, text lines with source ranges, table fragments, footnote boxes and reference resolutions. Store a digest of the source, resolved styles and glyph metrics. Every source text range appears exactly once in the main flow, excluding declared references and repeated table headers. Truncated content is never a successful layout.

Line breaking uses dynamic programming over legal spaces to minimize the sum of squared unused line widths, with zero penalty on the final paragraph line. Ties choose the earlier break. Preserve multiple spaces through explicitly defined advance widths; legal breaks consume the breaking space. The line source range includes consumed spaces, which are recorded without painting at line end, so coverage remains exact. An unbreakable token wider than the content box returns UNBREAKABLE_TEXT. Justification is outside baseline scope.

Tables have declared column widths; rows can split only at line boundaries shared by their cells. Repeat the header on subsequent pages. Footnotes stay on the same page as their callout and do not split. A callout block with a note that cannot fit on an otherwise empty page returns FOOTNOTE_TOO_LARGE. Page references reserve the width of four digits; right-align the resolved number within that fixed-width box and reject more than 9,999 pages.

Proposed CLI contracts are pagefoundry validate, layout, verify, inspect-page and export-svg.

## Small reference example

Use a content box 6,000 units high with zero block spacing and three one-line paragraphs of height 2,000 each. A footnote callout in the third paragraph has a note of height 1,000 including its separator. The third paragraph and note move to page 2; page 1 retains the first two paragraphs. A page reference to the third paragraph resolves to 2 without changing its reserved width.

## Functional requirements

PF01 Validate block IDs, style inheritance, figure dimensions, references and table spans before layout. The baseline permits no merged cells; reject them explicitly.

PF02 Measure every glyph from bundled metrics. The layout JSON and SVG must use the same advances; host font availability cannot change pagination.

PF03 Break paragraphs using the specified cost function. Support minimum widow and orphan line counts, keep-with-next and keep-together. If a required indivisible group exceeds an empty page, return BLOCK_TOO_LARGE.

PF04 Place blocks within page content bounds with explicit before/after spacing. Document whether adjacent spacing collapses; baseline spacing adds both values.

PF05 Allocate table rows and repeated headers deterministically. A header plus the minimum legal row fragment must fit on an empty page or fail with TABLE_FRAGMENT_TOO_LARGE.

PF06 Tentatively place main text and callouts, reserve the corresponding footnote area, then backtrack overflowing lines and their callouts. Footnotes follow callout order. A removed callout releases its note allocation before retrying.

PF07 Require monotonic progress when forming each page: consume at least one legal content fragment or return a specific oversize error. Prevent loops caused by keeps or footnote backtracking.

PF08 Resolve page references after pagination using the reserved fixed-width boxes. Resolution cannot change line widths or trigger another pagination pass.

PF09 Support incremental relayout by reusing pages before the earliest affected block. Reused pages must match a complete fresh layout byte for byte. A conservative full relayout is the correctness baseline.

PF10 Publish page sets atomically. If layout is cancelled or validation fails, the previously selected complete document remains available.

## Workbench and operator flow

Provide a source tree, style editor, page thumbnails and a box inspector. Selecting a line highlights its source range, width and break cost. Show why a paragraph or table fragment moved to the next page. The user can edit content, compare page digests and inspect footnote reservations and repeated headers.

## Acceptance and failure checks

PF-A01 Compare line breaks for 200 short paragraphs against an independent exhaustive break enumerator using the exact cost and tie rules.

PF-A02 Hand-check fixtures for a widow, orphan, chained keeps, oversized figure, long token, repeated table header and a row split across pages.

PF-A03 Build cases where adding a footnote moves its callout and changes the note set. All accepted layouts must terminate with correct callout/note page equality.

PF-A04 Independently verify source coverage, no overlapping boxes, page bounds, baseline spacing, table continuation and reference page numbers.

PF-A05 Repeat on the same source and metrics; canonical layout JSON must be byte-identical. Browser zoom cannot alter layout data.

PF-A06 Apply 100 seeded edits to an original document. Incremental output must match full relayout, including references and table fragments.

PF-A07 Cancel export and terminate page-set publication. Reopening must never combine pages from different layout generations.

## Resource targets and milestones

Use a generated 100-page report with 20 tables, 50 footnotes and 100 references. Target full layout below 30 seconds and relayout after an edit in the last ten pages below five seconds. Record page count, text size, layout time and SVG size. Cap a paragraph at 5,000 words and a document at 100,000 blocks by default.

Milestones are source and metric contracts; line breaking oracle; block pagination; tables and keeps; footnote backtracking; fixed-width references and incremental comparison; page inspector and evidence. The first slice paginates plain paragraphs into inspectable boxes. Completion requires all PF checks and a documented supported-format boundary.

# PacketChronicle

## Purpose and end state

Build a deterministic discrete event simulator for fictional packet networks. A user compares queueing policies and a simplified reliable transport, then explains how congestion, serialization and retransmission affect delivery. Every delivered byte and every dropped packet must be accounted for through a reproducible event history.

The earlier replay work consumed events already recorded. This engine generates causally related events from network and transport rules. A complete workflow imports a topology, runs a seeded scenario, inspects queues and flow progress, saves a checkpoint and resumes to exactly the same final state.

## Scope and components

Implement a priority event queue, topology validator, directed links, bounded queues, fixed routes, packet source/sink, reliable byte-stream transport, checkpoint manager, conservation checker and animation workbench. Required policies are FIFO and per-flow deficit round robin. Include tail-drop buffers and explicit link up/down events.

Everything runs as data in one process. The simulator must not send real packets, open raw sockets, discover networks or model attacks. Exclude security work, protocol certification, wireless radio models, adaptive routing and claims to reproduce a particular TCP implementation. The reliable transport is a documented educational protocol with its own exact semantics.

## Scenario and event contracts

Version 1 input contains nodes, directed links, fixed flow routes, packet payload sizes, queue policy, seed and scheduled failures. Each link declares bandwidth_bits_per_second, propagation_delay_ns and buffer_capacity_bytes. Time is a nonnegative integer number of nanoseconds. Serialization time is ceil(packet_bits*1000000000/bandwidth); bandwidth must be positive. Reject disconnected route steps, nonpositive sizes and time overflow.

Events order by simulation_time, phase and monotonic sequence. Phases are topology changes, transmission completions, packet arrivals, timer expirations and application sends. A newly scheduled same-time event may not use an earlier phase than the event currently executing; reject this with EVENT_PHASE_ERROR. Zero-delay causality uses later phases or the next nanosecond as specified by each operation. Sequence numbers and pseudo-random generator state are part of checkpoints.

A link's buffer counts waiting packets only; one transmitting packet is accounted for separately. At transmission start remove the packet from the waiting queue and freeze its completion time. On link down, drop waiting packets and abort the in-service packet with LINK_DOWN; packets whose serialization already completed remain in propagation. Drops are permanent packet outcomes, although a transport may later retransmit the same byte range in a new packet.

Transport uses fixed-size data segments with a shorter final segment, sequence numbers as byte offsets, cumulative ACKs and bounded out-of-order buffering. Each data packet has a 40-byte header; ACK packets are 40 bytes. Link serialization and queue occupancy count all packet bytes. Each flow declares receive_buffer_bytes; excess out-of-order segments are dropped as RECEIVE_BUFFER_FULL. Every data arrival, including a duplicate, immediately produces the current cumulative ACK. ACKs travel on declared reverse routes and consume link capacity.

Use a fixed retransmission timeout, initially four outstanding segments, and a configurable maximum of 64. Maintain a credit counter for newly acknowledged segments; when credits reach the current congestion window, subtract that window and increase it by one segment, up to the maximum. Partial final segments earn one credit. Timeout clears credits, resets the window to one segment and retransmits the oldest unacknowledged segment. Duplicate ACKs do not trigger fast retransmit. This contract is intentionally separate from standardized TCP.

Proposed CLI contracts are packetchronicle validate, run, checkpoint, resume, inspect-flow and verify.

## Small reference example

Send a data packet with 1,000 payload bytes and the 40-byte header over an idle 1,000,000-bit/second link with 1,000,000 ns propagation delay. Its serialization takes 8,320,000 ns and arrival occurs at 9,320,000 ns. An identical queued packet finishes serialization at 16,640,000 ns and arrives at 17,640,000 ns. These exact values form the initial timing fixture.

## Functional requirements

PC01 Execute events in the total order above and never move simulation time backward. A fixed input and seed produce the same canonical event digest.

PC02 Model serialization, propagation, queue admission and tail drop as separate steps. Queue capacity must not be exceeded even when arrivals share a timestamp.

PC03 Implement FIFO and deficit round robin with a byte quantum and persistent per-flow deficit. A packet larger than the quantum eventually transmits when sufficient deficit accumulates.

PC04 Assign every created packet exactly one current state: waiting, transmitting, propagating, delivered or dropped. Record source, flow, sequence range and retransmission lineage.

PC05 Reliable receivers deliver each application byte once and in order. Duplicate packets may consume capacity, but cannot duplicate application output or advance cumulative ACK beyond a missing range.

PC06 Give each retransmission timer a generation token. ACK processing invalidates stale timers; a stale event cannot retransmit data already acknowledged.

PC07 Use deterministic pseudo-random streams per declared loss source, derived from the scenario seed and source ID. Changing UI animation speed cannot change loss or event order.

PC08 Checkpoint only between event executions. Persist the pending heap, generator state, queue deficits, packet states, transport state, counters and next event sequence number atomically.

PC09 Resume with matching engine and scenario versions. A mismatch fails before execution. The resumed final state and event digest must match uninterrupted execution.

PC10 Distinguish COMPLETED, HORIZON_REACHED, EVENT_LIMIT, CANCELLED and FAILED. Completion requires every required flow to finish and all relevant packet/timer work to settle; reaching a time horizon is not success by itself.

## Workbench and operator flow

Provide a topology canvas, event-step control, queue occupancy charts, per-flow delivery and retransmission views, and a packet lifecycle inspector. Animation reads an execution trace or sampled state; it never drives the simulation clock. The user can compare queue policies using the same scenario and inspect checkpoint equivalence.

## Acceptance and failure checks

PC-A01 On a single idle link, independently calculate serialization plus propagation arrival times for one packet and a back-to-back packet train. Match exact nanoseconds.

PC-A02 Hand-check queue overflow, equal-time arrivals, link failure mid-transmission and a failure exactly at completion time using the defined phase order.

PC-A03 Independently assert packet-state conservation after every event on 200 generated small scenarios. No packet is simultaneously delivered and dropped.

PC-A04 Compare deficit round robin output with a separate round-by-round scheduler. Check persistent service for several eligible flows and packets larger than one quantum.

PC-A05 Introduce loss, duplicate packets and late ACKs. Application bytes match the generated source exactly once, and obsolete timers have no effect.

PC-A06 Save and resume at 20 different event boundaries. Final state, counters, delivered bytes and event digest equal uninterrupted execution.

PC-A07 Run to a short horizon with unfinished flows. The result is HORIZON_REACHED, with remaining work explicit; cancellation cannot publish COMPLETED.

## Resource targets and milestones

Target 250,000 processed events within 30 seconds on a 50-node, 100-link topology. Record full-trace versus sampled-trace cost. Default limits are one million events, 1,000 active flows and 100 MiB trace output. Trace limits may reduce recorded detail but cannot silently change the simulated state.

Milestones are time/event contracts; links and conservation oracle; FIFO and failures; deficit scheduling; reliable transport and timer generations; checkpoint equivalence; workbench and benchmark. The first slice reproduces one analytically timed packet train. Completion requires all PC checks and a clear account of the simplified transport assumptions.

# CinderVM

## Purpose and end state

Build a small typed language, a compiler with static single assignment intermediate representation, and a bytecode virtual machine. A developer traces a program from source through optimization to execution and checks that each representation preserves its behavior. The difficult work is semantic equivalence, especially around branches, loops, overflow and traps.

This extends the previous algorithmic engines into language implementation. A complete workflow validates source, runs a direct interpreter, compiles to an intermediate representation, optimizes it, verifies bytecode and compares execution results across all three paths.

## Scope and components

Implement a lexer, parser, type checker, direct AST interpreter, control-flow graph builder, SSA construction, optimizer, SSA destruction, bytecode emitter, verifier and virtual machine. The workbench shows source spans, control-flow edges, SSA values, bytecode and stepping state.

Language version 1 supports integer and Boolean values, local variables, assignment, lexical scopes, functions, calls, if/else, while, return and print. Parameters and return types are explicit. Exclude arrays, heap objects, closures, generics, modules, concurrency, native calls, JIT compilation and use of an existing compiler backend such as LLVM. All source fixtures are original and fictional.

## Language and bytecode contracts

INTEGER is a signed 64-bit value. Addition, subtraction, multiplication and unary negation trap on overflow. Division truncates toward zero; division by zero and minimum-integer divided by -1 trap. Boolean operators short-circuit left to right. Operands and function arguments evaluate left to right. A variable must be definitely assigned on every path before use. Functions are checked for a return on every reachable exit; recursion is permitted within a configured call-depth limit.

The grammar uses braces for blocks, semicolons for statements, explicit variable declarations and == for equality. Strings are outside scope. Print accepts one integer or Boolean and writes a canonical line, with lowercase true/false. The observable result is ordered output, returned main value or a trap code and original source span. An internal instruction count is diagnostic, not a language result.

SSA must give each value one definition and associate phi inputs with predecessor edges. The bytecode format contains magic, version, typed functions, constants, instructions and a source map. Instructions are fixed decoded records with numeric indices; branch targets identify instruction boundaries. Imported bytecode must pass type, stack/register, branch and call-signature checks before execution. Proposed CLI contracts are cindervm check, interpret, compile, inspect-ir, verify-bytecode and run.

## Small reference example

Use fn name(parameters) -> int or bool for functions and let name: int = expression; for a declaration. The program fn main() -> int { let x: int = 2; while (x < 5) { x = x + 1; } print(x); return x; } prints one line containing 5 and returns 5. All three execution paths must agree. The program fn main() -> int { let x: int = 1 / 0; return 7; } traps even though x is never read.

## Functional requirements

CV01 Preserve exact source spans from tokens to diagnostics and traps. Report syntax and type errors before generating executable output.

CV02 Implement the direct interpreter independently from bytecode generation. It uses AST semantics, not production instruction handlers.

CV03 Build control-flow graphs with explicit terminators and predecessor lists. Remove unreachable blocks only after type-checking rules have been applied consistently.

CV04 Compute dominance, insert phi nodes and rename variables into SSA. A verifier checks dominance of every use, unique definitions and complete phi edge coverage.

CV05 Optimize with constant propagation, constant branch folding, dead-code elimination and common subexpression elimination within a block. Preserve the order and presence of possible traps and output effects.

CV06 Do not erase an unused division that may trap or hoist a potentially trapping expression over a branch. Pure total expressions can be removed when their values are unused.

CV07 Lower phi nodes through edge copies. Split critical edges and resolve parallel-copy cycles with temporary registers. A sequential copy implementation that overwrites a needed source is invalid.

CV08 Verify bytecode before execution. Reject invalid opcodes, type mismatches, undefined registers, illegal targets, bad calls and a missing function terminator with BYTECODE_INVALID.

CV09 Apply a deterministic VM instruction budget and call-depth limit. Return EXECUTION_LIMIT separately from a language trap. A direct-interpreter step budget is a separate guard and need not equal VM instructions.

CV10 Publish compiled artifacts only after IR and bytecode verification. Preserve the unoptimized IR and pass-by-pass changes for inspection, with declared trace-size limits.

## Workbench and operator flow

Provide a source editor, diagnostics, AST view, control-flow/SSA view, optimization diff, bytecode listing and VM stepper. Highlight the current source span and register values. A comparison run shows interpreter, unoptimized VM and optimized VM outcomes side by side, with a saved input digest and configuration.

## Acceptance and failure checks

CV-A01 Run 1,000 generated terminating well-typed programs through the interpreter, unoptimized compiler and optimized compiler. Ordered output and return value or trap code/span must match exactly.

CV-A02 Hand-check short-circuit expressions, negative division, integer boundaries, nested scopes, definite assignment, recursive calls and early returns.

CV-A03 Include loops with loop-carried phi nodes, diamonds, critical edges and copy cycles. IR verification must pass after each transformation that promises valid SSA.

CV-A04 Test an unused division by zero, an overflow on only one branch and output before a trap. Every optimization preserves the observable order and trap source span.

CV-A05 Mutate at least 200 valid bytecode artifacts with wrong types, invalid targets and truncated functions. Verification rejects them without executing an instruction.

CV-A06 Repeat compilation with the same source and options. Canonical bytecode and source maps must be byte-identical.

CV-A07 Run an infinite loop and excessive recursion with fixed limits. The engine returns EXECUTION_LIMIT and never labels either case a normal result. Terminated publication leaves no selected invalid artifact.

## Resource targets and milestones

Target compilation of a generated 10,000-line programme in under ten seconds and one million VM instructions in under ten seconds. Use original fixtures with fixed seeds and report instruction mix. Default caps are 100,000 AST nodes, one million IR instructions, 256 call frames and ten million VM steps per run.

Milestones are grammar and semantic fixtures; type checker and AST interpreter; control-flow and SSA verification; bytecode and VM; optimization equivalence; phi lowering and mutation tests; workbench and release evidence. The first slice parses, checks and interprets expressions and straight-line functions. Completion requires all CV checks and an explicit supported-language specification.
