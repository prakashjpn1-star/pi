# Component hand-offs

These are implementation boundaries for PageFoundry. The controller, CLI and browser call the same headless services; none may bypass an engine invariant. Data passed between stages is immutable unless the owner below explicitly maintains reversible or simulated state.

| Component | Input | Output | Invariant |
| --- | --- | --- | --- |
| Style and metrics resolver | ASCII document + style inheritance + original glyph metrics | resolved integer-unit styles and source objects | Reject cycles, missing references and unsupported characters; no host-font layout dependency. |
| Paragraph line breaker | text runs + fixed reference boxes + content width | minimum-cost legal lines + exact coverage | DP squared spare width, final-line zero penalty, deterministic earlier-break ties. |
| Block/table fragmenter | line boxes + fixed column widths + keep/widow/orphan rules | legal fragments + shared row-grid cuts | Repeated headers are repetitions; source coverage counts each source object once. |
| Page and footnote allocator | legal fragments + page capacity + callout dependencies | tentative then committed page state | Moving callout releases its reservation; every page consumes a fragment or reports oversize. |
| References incremental layout and export | committed page model + source/style/metrics digests | resolved page references + identical JSON/SVG page set | Four-digit reservations prevent reference reflow; reused prefix requires continuation-state agreement. |

The [component designs](design/README.md) describe the algorithms and diagrams. The [schema catalogue](../schemas/README.md) defines transport structure; [format contracts](../formats/README.md) define cross-field and semantic checks that JSON Schema cannot prove. Every implementation change must keep [traceability](traceability.md) current.
