# pi

Eight independent engine projects, organised in one public repository. Each folder contains its own requirements, architecture, component designs, Mermaid diagrams, schemas, worked examples and acceptance plan.

| Project | What it does |
| --- | --- |
| [ForgeWeave](forgeweave/README.md) | A build should explain why it reran an action and why it trusted a cached file. ForgeWeave builds a fictional Pune workshop workspace from a frozen source revision, discovers literal includes and publishes only verified artifacts. |
| [PrismQuery](prismquery/README.md) | A query plan is useful only if every execution strategy preserves the answer. PrismQuery runs fictional Indian workshop catalogue queries with its own planner and operators, explaining joins, NULLs, estimates and disk spill. |
| [LexiShard](lexishard/README.md) | Search fictional library notes and inspect why each result matched. LexiShard owns token positions, Boolean/phrase evaluation, generation statistics and BM25 ranking through updates, deletion and compaction. |
| [ConstraintHarbor](constraintharbor/README.md) | Model a fictional workshop allocation and see the difference between a feasible answer, a completed proof and an unfinished search. ConstraintHarbor combines reversible domains, sound propagation and deterministic search with inspectable explanations. |
| [PlanarMosaic](planarmosaic/README.md) | Overlay two fictional site-plan polygon sets and inspect exact intersections, faces, holes and triangles. PlanarMosaic keeps rational geometry authoritative; the SVG is only a readable approximation. |
| [PageFoundry](pagefoundry/README.md) | Lay out a fictional Pune workshop report and explain why a line, table row or footnote moved to the next page. PageFoundry owns line breaking and pagination rather than delegating them to browser print or a word processor. |
| [PacketChronicle](packetchronicle/README.md) | Inspect congestion and reliable byte delivery in a fictional packet network generated entirely in memory. PacketChronicle explains every serialization delay, queued packet, drop, acknowledgement and retransmission through deterministic simulated events. |
| [CinderVM](cindervm/README.md) | Follow a small typed programme through AST interpretation, SSA optimisation and verified bytecode. CinderVM makes overflow, traps, phi inputs and edge copies visible so the three execution paths can be compared meaningfully. |

The writing uses clear Indian English. Fixtures are fictional Indian workshop/library/report examples where relevant; no real customer, employer or personal data is included. Language and character-set limitations remain explicit.

**Stage:** documentation and design baseline, 1 December 2026. Runtime implementations, working browser applications and measured acceptance results are not included.

Shared contracts: [offline environment and engineering rules](shared/engineering-contracts.md), [Indian English and fixture conventions](shared/indian-context.md), [source archive](docs/source/README.md). Public repository with the [MIT licence](LICENSE). Each project remains independently buildable in its planned design; pi is an organisational group, not a ninth shared runtime engine.

Start with the [source review](docs/review.md) and [shared run lifecycle](docs/lifecycle.md), then open any project folder. Every project documentation guide links requirements, HLD, LLD, API, data model, security, operations, acceptance, traceability and delivery plans.
