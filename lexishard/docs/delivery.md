# Delivery milestones and current status

Generate 20,000 documents totaling about 50 MiB. Target indexing within 120 seconds and a median below 500 ms for each of 50 fixed warm-cache queries, k=20. Report query distribution, corpus statistics, index size and process memory. Cap individual documents at 1 MiB and queries at 64 terms by default.

Milestones are analyzer and corpus oracle; positional segments; Boolean and phrase evaluation; ranking and top-k; revisions and snapshot statistics; compaction and fault recovery; workbench and evidence. The first slice builds one segment and answers a term query. Completion requires all LS checks, including score preservation after compaction.

1 December 2026: documentation/design baseline. Runtime core, actual CLI/browser, original fixture generators, independent checker, tests and measured reports remain implementation deliverables. Acceptance is NOT RUN.

Each milestone records runnable commands, commit, actual results/failures and next task. First verify the permitted offline interpreter/toolchain. Programme eligibility and participant-authored answers remain separate gates; this repository performs no submission and claims no approval.
