# CinderVM original requirements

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

The [shared original clauses](../../docs/source/requirements-extract.md) apply as well.
