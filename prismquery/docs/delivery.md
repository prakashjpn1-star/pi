# Delivery milestones and current status

Use a 100,000-row fact table and three 1,000-row dimensions. Target under 30 seconds for a specified selective join and grouped aggregate, and under 60 seconds for external sorting of the fact table. Record row widths and selected plan. The default operator workspace is 32 MiB; peak process memory has the shared 1 GiB target. Check cancellation within one second at the supported fixture scale.

Milestones are semantic fixtures and importer; parser and binder; unoptimized executor; joins and aggregates; optimizer and cost estimates; spill and cancellation; browser plans and release comparison. The first slice handles scan, typed projection and filter. Completion requires all PQ checks and an explicit unsupported-syntax catalogue.

1 December 2026: documentation/design baseline. Runtime core, actual CLI/browser, original fixture generators, independent checker, tests and measured reports remain implementation deliverables. Acceptance is NOT RUN.

Each milestone records runnable commands, commit, actual results/failures and next task. First verify the permitted offline interpreter/toolchain. Programme eligibility and participant-authored answers remain separate gates; this repository performs no submission and claims no approval.
