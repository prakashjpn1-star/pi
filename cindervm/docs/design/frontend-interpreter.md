# Grammar types and independent AST semantics

The source uses let as a declared mutable local, including the given loop example. Add/subtract/multiply/negate overflow trap; MIN/-1 traps rather than wrapping. Print supports int/bool only with lowercase Boolean text.

```mermaid
flowchart TD
    N0["Parse the frozen int/bool grammar and retain exact byte spans."] --> N1
    N1["Check lexical scopes, explicit parameter/return types and definite assignment across all paths."] --> N2
    N2["Interpret AST directly using checked signed-64-bit arithmetic and left-to-right short circuit semantics."] --> N3
    N3["Report guest trap/span separately from syntax/type failure and execution limits."]
```

## Operation

1. Parse the frozen int/bool grammar and retain exact byte spans.
2. Check lexical scopes, explicit parameter/return types and definite assignment across all paths.
3. Interpret AST directly using checked signed-64-bit arithmetic and left-to-right short circuit semantics.
4. Report guest trap/span separately from syntax/type failure and execution limits.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| CV01 | Preserve exact source spans from tokens to diagnostics and traps. Report syntax and type errors before generating executable output. | CV-A01, CV-A02 |
| CV02 | Implement the direct interpreter independently from bytecode generation. It uses AST semantics, not production instruction handlers. | CV-A01 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.
