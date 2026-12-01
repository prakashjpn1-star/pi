# High-level design

Lay out a fictional Pune workshop report and explain why a line, table row or footnote moved to the next page. PageFoundry owns line breaking and pagination rather than delegating them to browser print or a word processor.

```mermaid
flowchart LR
    Document --> Resolve["Styles, references and glyph metrics"] --> Lines["Dynamic-programming line breaking"] --> Blocks["Tables and keep constraints"] --> Pages["Footnote-aware pagination"] --> References["Fixed-width page references"] --> Verify["Coverage and page checks"]
```

Integer layout units and original bundled glyph metrics determine the page model. SVG and zoom observe that model. The baseline supports printable ASCII, so Indian English does not imply Devanagari or complex-script shaping.

The browser and CLI share an application service layer. A lightweight local controller validates immutable input identity, admits one heavy job and launches at most two workers. It never supplies the algorithmic answer. A result is selected only when complete and verified; cancellation and limits remain explicit outcomes.

## Responsibilities

| Component | Owns |
| --- | --- |
| [Document styles exact units and glyph metrics](design/styles-metrics.md) | Validate stable IDs, acyclic style inheritance, references and declared geometry. |
| [Optimal line breaks and source-range accounting](design/line-breaking.md) | Enumerate legal space breaks and exact integer advances, preserving repeated spaces. |
| [Block spacing table fragments and repeated headers](design/tables-blocks.md) | Add before/after spacing rather than silently collapsing it. |
| [Footnote reservation keeps and monotonic page progress](design/footnote-pagination.md) | Tentatively place main fragments and their callouts. |
| [Fixed-width references incremental reuse and publication](design/references-incremental.md) | Reserve a four-digit-width box before line breaking. |

## Example journey

Three 2,000-unit one-line paragraphs fill a 6,000-unit content box. A 1,000-unit footnote on paragraph three moves that paragraph and note to page two. Its reserved-width page reference resolves to 2.

```mermaid
sequenceDiagram
    actor U as Workbench user
    participant A as Shared CLI and API layer
    participant W as Engine worker
    participant V as Independent checker
    participant S as Artifact selector
    U->>A: Validate a fixed input revision
    A->>W: Admit bounded run with configuration
    W->>W: Execute engine stages with cancellation checks
    W->>V: Candidate result and provenance
    V-->>W: Semantic verification or concrete discrepancy
    W->>S: Complete verified artifact manifest
    S-->>U: Selected result or explicit failure/limit
```

No network/cloud or private data dependency enters the required core.
