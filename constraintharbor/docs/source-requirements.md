# ConstraintHarbor original requirements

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

The [shared original clauses](../../docs/source/requirements-extract.md) apply as well.
