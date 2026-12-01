# Product and software requirements

Follow a small typed programme through AST interpretation, SSA optimisation and verified bytecode. CinderVM makes overflow, traps, phi inputs and edge copies visible so the three execution paths can be compared meaningfully.

## Outcome and scope

Build a small typed language, a compiler with static single assignment intermediate representation, and a bytecode virtual machine. A developer traces a program from source through optimization to execution and checks that each representation preserves its behavior. The difficult work is semantic equivalence, especially around branches, loops, overflow and traps.

This extends the previous algorithmic engines into language implementation. A complete workflow validates source, runs a direct interpreter, compiles to an intermediate representation, optimizes it, verifies bytecode and compares execution results across all three paths.

Implement a lexer, parser, type checker, direct AST interpreter, control-flow graph builder, SSA construction, optimizer, SSA destruction, bytecode emitter, verifier and virtual machine. The workbench shows source spans, control-flow edges, SSA values, bytecode and stepping state.

Language version 1 supports integer and Boolean values, local variables, assignment, lexical scopes, functions, calls, if/else, while, return and print. Parameters and return types are explicit. Exclude arrays, heap objects, closures, generics, modules, concurrency, native calls, JIT compilation and use of an existing compiler backend such as LLVM. All source fixtures are original and fictional.

## Functional requirements

| ID | Required behaviour |
| --- | --- |
| CV01 | Preserve exact source spans from tokens to diagnostics and traps. Report syntax and type errors before generating executable output. |
| CV02 | Implement the direct interpreter independently from bytecode generation. It uses AST semantics, not production instruction handlers. |
| CV03 | Build control-flow graphs with explicit terminators and predecessor lists. Remove unreachable blocks only after type-checking rules have been applied consistently. |
| CV04 | Compute dominance, insert phi nodes and rename variables into SSA. A verifier checks dominance of every use, unique definitions and complete phi edge coverage. |
| CV05 | Optimize with constant propagation, constant branch folding, dead-code elimination and common subexpression elimination within a block. Preserve the order and presence of possible traps and output effects. |
| CV06 | Do not erase an unused division that may trap or hoist a potentially trapping expression over a branch. Pure total expressions can be removed when their values are unused. |
| CV07 | Lower phi nodes through edge copies. Split critical edges and resolve parallel-copy cycles with temporary registers. A sequential copy implementation that overwrites a needed source is invalid. |
| CV08 | Verify bytecode before execution. Reject invalid opcodes, type mismatches, undefined registers, illegal targets, bad calls and a missing function terminator with BYTECODE_INVALID. |
| CV09 | Apply a deterministic VM instruction budget and call-depth limit. Return EXECUTION_LIMIT separately from a language trap. A direct-interpreter step budget is a separate guard and need not equal VM instructions. |
| CV10 | Publish compiled artifacts only after IR and bytecode verification. Preserve the unoptimized IR and pass-by-pass changes for inspection, with declared trace-size limits. |

## Quality and workload

Target compilation of a generated 10,000-line programme in under ten seconds and one million VM instructions in under ten seconds. Use original fixtures with fixed seeds and report instruction mix. Default caps are 100,000 AST nodes, one million IR instructions, 256 call frames and ten million VM steps per run.

Milestones are grammar and semantic fixtures; type checker and AST interpreter; control-flow and SSA verification; bytecode and VM; optimization equivalence; phi lowering and mutation tests; workbench and release evidence. The first slice parses, checks and interprets expressions and straight-line functions. Completion requires all CV checks and an explicit supported-language specification.

The [shared contracts](../../shared/engineering-contracts.md) add offline operation, bounded resources, artifact versioning and honest evidence. Numbers above are proposed pass bars, not measured results.
