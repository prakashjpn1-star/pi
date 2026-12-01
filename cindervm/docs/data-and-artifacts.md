# Data artifacts and lifecycle

INTEGER is a signed 64-bit value. Addition, subtraction, multiplication and unary negation trap on overflow. Division truncates toward zero; division by zero and minimum-integer divided by -1 trap. Boolean operators short-circuit left to right. Operands and function arguments evaluate left to right. A variable must be definitely assigned on every path before use. Functions are checked for a return on every reachable exit; recursion is permitted within a configured call-depth limit.

The grammar uses braces for blocks, semicolons for statements, explicit variable declarations and == for equality. Strings are outside scope. Print accepts one integer or Boolean and writes a canonical line, with lowercase true/false. The observable result is ordered output, returned main value or a trap code and original source span. An internal instruction count is diagnostic, not a language result.

SSA must give each value one definition and associate phi inputs with predecessor edges. The bytecode format contains magic, version, typed functions, constants, instructions and a source map. Instructions are fixed decoded records with numeric indices; branch targets identify instruction boundaries. Imported bytecode must pass type, stack/register, branch and call-signature checks before execution. Proposed CLI contracts are cindervm check, interpret, compile, inspect-ir, verify-bytecode and run.

```mermaid
erDiagram
    SOURCE_REVISION ||--|| BUILD : fixes
    FUNCTION ||--o{ BASIC_BLOCK : owns
    BASIC_BLOCK ||--o{ SSA_VALUE : defines
    PHI ||--o{ PREDECESSOR_INPUT : maps
    BUILD ||--|| BYTECODE : verifies
    RUN ||--o{ FRAME : executes
    SOURCE_MAP ||--o{ TRAP : locates
```

Formats and [JSON Schemas](../schemas/README.md) define proposed structures. Metadata is canonical UTF-8 JSON; wide integers/rationals use decimal strings. Validation checks identity, version, references and semantic bounds before selection.

## Publication and retained state

Construct candidate files in a controlled staging directory, complete and verify manifest hashes/lengths, flush data and directory metadata where supported, then atomically select one complete generation. Readers pin selected immutable artifacts. Failed/cancelled jobs preserve the previous selection and expose their actual status.

Pin-aware cleanup follows selected manifests and active runs. Reports and counterexamples are separate from regenerable templates. A checksum proves byte identity, not semantic correctness or universal hardware durability.
