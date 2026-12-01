# Delivery milestones and current status

Target compilation of a generated 10,000-line programme in under ten seconds and one million VM instructions in under ten seconds. Use original fixtures with fixed seeds and report instruction mix. Default caps are 100,000 AST nodes, one million IR instructions, 256 call frames and ten million VM steps per run.

Milestones are grammar and semantic fixtures; type checker and AST interpreter; control-flow and SSA verification; bytecode and VM; optimization equivalence; phi lowering and mutation tests; workbench and release evidence. The first slice parses, checks and interprets expressions and straight-line functions. Completion requires all CV checks and an explicit supported-language specification.

1 December 2026: documentation/design baseline. Runtime core, actual CLI/browser, original fixture generators, independent checker, tests and measured reports remain implementation deliverables. Acceptance is NOT RUN.

Each milestone records runnable commands, commit, actual results/failures and next task. First verify the permitted offline interpreter/toolchain. Programme eligibility and participant-authored answers remain separate gates; this repository performs no submission and claims no approval.
