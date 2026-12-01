# Language SSA and bytecode version 1

See [grammar](../language/grammar.ebnf). int is checked signed Int64, bool has true/false, and no strings/arrays/closures/modules exist. Addition/subtraction/multiplication/negation overflow, zero division and MIN/-1 trap. Division truncates toward zero. Short circuiting and operand/call evaluation are left to right. Print produces canonical integer or lowercase Boolean plus newline. let declares a mutable typed local; optional initialisation still requires definite assignment on every path.

CFG blocks have explicit terminators/predecessor edges. SSA phi inputs are keyed by incoming edge, definitions are unique and dominate uses (including edge-specific phi checks). Passes retain possible trap/output effects. After SSA destruction, mutable register validity replaces SSA validity; critical-edge copies and copy cycles are explicitly checked.

Proposed binary magic CVBC, little-endian u32 version, bounded function/type/constant/instruction/source-map section directory with checked offsets/lengths. Constants are int64 two’s-complement or Boolean; JSON inspection uses decimal strings. Fixed decoded instructions have numeric register/function/target indices and opcode/type metadata. Loader checks register definition/type flow, calls, targets and terminators before instruction zero.

Same source/options emit byte-identical code/maps. Stable spans survive optimisations. A deterministic VM budget and 256-frame default depth return EXECUTION_LIMIT, separate from a language trap or normal return. AST budget is a separate guard. Compile artifacts are selected only after promised IR and bytecode verifiers pass.
