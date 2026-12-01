# Requirement traceability

| Requirement | Behaviour | Design | Checks |
| --- | --- | --- | --- |
| CV01 | Preserve exact source spans from tokens to diagnostics and traps. Report syntax and type errors before generating executable output. | [Grammar types and independent AST semantics](design/frontend-interpreter.md) | CV-A01, CV-A02 |
| CV02 | Implement the direct interpreter independently from bytecode generation. It uses AST semantics, not production instruction handlers. | [Grammar types and independent AST semantics](design/frontend-interpreter.md) | CV-A01 |
| CV03 | Build control-flow graphs with explicit terminators and predecessor lists. Remove unreachable blocks only after type-checking rules have been applied consistently. | [Control flow dominance and SSA verification](design/cfg-ssa.md) | CV-A03 |
| CV04 | Compute dominance, insert phi nodes and rename variables into SSA. A verifier checks dominance of every use, unique definitions and complete phi edge coverage. | [Control flow dominance and SSA verification](design/cfg-ssa.md) | CV-A03 |
| CV05 | Optimize with constant propagation, constant branch folding, dead-code elimination and common subexpression elimination within a block. Preserve the order and presence of possible traps and output effects. | [Trap-aware propagation folding CSE and DCE](design/optimisation.md) | CV-A01, CV-A04 |
| CV06 | Do not erase an unused division that may trap or hoist a potentially trapping expression over a branch. Pure total expressions can be removed when their values are unused. | [Trap-aware propagation folding CSE and DCE](design/optimisation.md) | CV-A04 |
| CV07 | Lower phi nodes through edge copies. Split critical edges and resolve parallel-copy cycles with temporary registers. A sequential copy implementation that overwrites a needed source is invalid. | [Critical-edge splitting and parallel-copy resolution](design/ssa-lowering.md) | CV-A03 |
| CV08 | Verify bytecode before execution. Reject invalid opcodes, type mismatches, undefined registers, illegal targets, bad calls and a missing function terminator with BYTECODE_INVALID. | [Bytecode verification quotas and publication](design/bytecode-vm.md) | CV-A05 |
| CV09 | Apply a deterministic VM instruction budget and call-depth limit. Return EXECUTION_LIMIT separately from a language trap. A direct-interpreter step budget is a separate guard and need not equal VM instructions. | [Bytecode verification quotas and publication](design/bytecode-vm.md) | CV-A07 |
| CV10 | Publish compiled artifacts only after IR and bytecode verification. Preserve the unoptimized IR and pass-by-pass changes for inspection, with declared trace-size limits. | [Bytecode verification quotas and publication](design/bytecode-vm.md) | CV-A06, CV-A07 |

All acceptance items are retained in the [execution report](acceptance-report.md). Shared offline/version/artifact/limit/evidence clauses are mandatory in addition to these project IDs; their source is [archived](../../docs/source/requirements-extract.md). Coverage is a plan, not a pass.
