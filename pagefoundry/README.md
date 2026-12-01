# PageFoundry

Lay out a fictional Pune workshop report and explain why a line, table row or footnote moved to the next page. PageFoundry owns line breaking and pagination rather than delegating them to browser print or a word processor.

Integer layout units and original bundled glyph metrics determine the page model. SVG and zoom observe that model. The baseline supports printable ASCII, so Indian English does not imply Devanagari or complex-script shaping.

```mermaid
flowchart LR
    Document --> Resolve["Styles, references and glyph metrics"] --> Lines["Dynamic-programming line breaking"] --> Blocks["Tables and keep constraints"] --> Pages["Footnote-aware pagination"] --> References["Fixed-width page references"] --> Verify["Coverage and page checks"]
```

Start with [requirements](docs/requirements.md), [high-level design](docs/high-level-design.md), [low-level component index](docs/design/README.md) and [acceptance plan](docs/acceptance-plan.md).

[JSON Schemas](schemas/README.md), [examples](examples/README.md) and [format/protocol notes](formats/README.md) make the proposed contracts concrete. [Shared offline contracts](../shared/engineering-contracts.md) and [Indian English conventions](../shared/indian-context.md) apply.

**Stage:** documentation baseline, 1 December 2026. Product implementation and acceptance are NOT RUN. MIT [licence](LICENSE). These are AI-assisted design documents; participant-authored submissions and programme approval remain separate.
