# Bytecode verification quotas and publication

Default limits are 100,000 AST nodes, one million IR instructions, 256 frames and ten million VM steps. EXECUTION_LIMIT is not a language trap or normal return. Stop invalid bytecode before its first instruction.

```mermaid
flowchart TD
    N0["Emit deterministic typed fixed records, constants, functions and source map."] --> N1
    N1["Verify indices, types, control targets, defined registers, calls and terminators before executing."] --> N2
    N2["Run with bounded instruction count and call depth; keep interpreter budget separate."] --> N3
    N3["Select artifacts only after verification and retain bounded pass-by-pass inspection."]
```

## Operation

1. Emit deterministic typed fixed records, constants, functions and source map.
2. Verify indices, types, control targets, defined registers, calls and terminators before executing.
3. Run with bounded instruction count and call depth; keep interpreter budget separate.
4. Select artifacts only after verification and retain bounded pass-by-pass inspection.

## Required checks

| Requirement | Contract | Acceptance |
| --- | --- | --- |
| CV08 | Verify bytecode before execution. Reject invalid opcodes, type mismatches, undefined registers, illegal targets, bad calls and a missing function terminator with BYTECODE_INVALID. | CV-A05 |
| CV09 | Apply a deterministic VM instruction budget and call-depth limit. Return EXECUTION_LIMIT separately from a language trap. A direct-interpreter step budget is a separate guard and need not equal VM instructions. | CV-A07 |
| CV10 | Publish compiled artifacts only after IR and bytecode verification. Preserve the unoptimized IR and pass-by-pass changes for inspection, with declared trace-size limits. | CV-A06, CV-A07 |

## Interface failure and evidence

Inputs carry exact run/input/config/artifact identity and bounded data. Outputs distinguish complete result, invalid input, resource limit, cancellation and internal failure. Stale inputs cannot silently change an active computation. No partial artifact becomes complete.

The component records bounded counters/reasons and reproducible source locations/IDs. Its independent check must use meaningfully different code. [Acceptance](../acceptance-plan.md) and [formats](../../formats/README.md) define evidence and representation. Runtime checks are NOT RUN.
