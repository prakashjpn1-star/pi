# Requirement traceability

| Requirement | Behaviour | Design | Checks |
| --- | --- | --- | --- |
| CH01 | Propagate to a fixed point after each assignment. Each domain removal records its variable, removed value, constraint ID and current decision level. | [Reversible domains and propagation queue](design/trail.md) | CH-A01, CH-A02 |
| CH02 | Use a reversible trail so backtracking restores domains, propagator state and objective bounds exactly. Sibling branches cannot inherit removals from an abandoned branch. | [Reversible domains and propagation queue](design/trail.md) | CH-A05 |
| CH03 | Equality and table constraints remove unsupported values. Linear constraints perform sound bounds filtering. Stronger filtering is allowed only with independent soundness checks. | [Reversible domains and propagation queue](design/trail.md) | CH-A02, CH-A03 |
| CH04 | For all-different, build the variable/value bipartite graph and detect absence of a full matching. A Hall conflict can prove infeasibility even when no two domains are singleton-equal. | [All-different matching and declared strength](design/matching.md) | CH-A03 |
| CH05 | Search returns a satisfying assignment only after an independent full evaluation of every original constraint. A verification failure is an engine error. | [Finite domains objective and independent verifier](design/model.md) | CH-A01 |
| CH06 | Branch-and-bound maintains an incumbent and a sound optimistic objective bound. Equal objective branches may be pruned only if the output contract does not promise enumeration of all optima. | [Deterministic DFS branch bounds and status](design/search.md) | CH-A01, CH-A04 |
| CH07 | Cancellation and node limits preserve the strongest proven result. Report LIMIT with an incumbent when search is incomplete; UNSAT is forbidden after an incomplete search. | [Deterministic DFS branch bounds and status](design/search.md) | CH-A04 |
| CH08 | For an UNSAT model, offer a deletion-based irreducible conflict subset. Each constraint removal is checked by a complete solve. If conflict reduction hits its own limit, return PARTIAL_CONFLICT without claiming irreducibility. | [Irreducible conflict reduction and bounded traces](design/conflicts-traces.md) | CH-A06 |
| CH09 | Verify all imported assignments without running search. Report every violated constraint in stable ID order and missing or out-of-domain variables. | [Finite domains objective and independent verifier](design/model.md) | CH-A01, CH-A03 |
| CH10 | Persist bounded explanation traces and complete result manifests. Trace truncation must be declared and cannot truncate the actual search or change its outcome. | [Irreducible conflict reduction and bounded traces](design/conflicts-traces.md) | CH-A07 |

All acceptance items are retained in the [execution report](acceptance-report.md). Shared offline/version/artifact/limit/evidence clauses are mandatory in addition to these project IDs; their source is [archived](../../docs/source/requirements-extract.md). Coverage is a plan, not a pass.
