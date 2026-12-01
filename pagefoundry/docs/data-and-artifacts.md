# Data artifacts and lifecycle

Version 1 input contains document_id, page geometry, named styles and ordered blocks with stable IDs. Use integer layout units, 1/100 of a point. Styles define font size, line spacing, margins, text alignment and paragraph controls. All metrics and break calculations use integer units. Source text offsets are code-point offsets in the supported ASCII subset.

Each output page contains numbered content boxes, text lines with source ranges, table fragments, footnote boxes and reference resolutions. Store a digest of the source, resolved styles and glyph metrics. Every source text range appears exactly once in the main flow, excluding declared references and repeated table headers. Truncated content is never a successful layout.

Line breaking uses dynamic programming over legal spaces to minimize the sum of squared unused line widths, with zero penalty on the final paragraph line. Ties choose the earlier break. Preserve multiple spaces through explicitly defined advance widths; legal breaks consume the breaking space. The line source range includes consumed spaces, which are recorded without painting at line end, so coverage remains exact. An unbreakable token wider than the content box returns UNBREAKABLE_TEXT. Justification is outside baseline scope.

Tables have declared column widths; rows can split only at line boundaries shared by their cells. Repeat the header on subsequent pages. Footnotes stay on the same page as their callout and do not split. A callout block with a note that cannot fit on an otherwise empty page returns FOOTNOTE_TOO_LARGE. Page references reserve the width of four digits; right-align the resolved number within that fixed-width box and reject more than 9,999 pages.

Proposed CLI contracts are pagefoundry validate, layout, verify, inspect-page and export-svg.

```mermaid
erDiagram
    DOCUMENT ||--o{ BLOCK : orders
    STYLE ||--o{ BLOCK : measures
    GLYPH_METRICS ||--o{ TEXT_LINE : advances
    PAGE ||--o{ CONTENT_BOX : places
    PAGE ||--o{ FOOTNOTE_BOX : reserves
    TABLE ||--o{ ROW_FRAGMENT : continues
    REFERENCE ||--|| TARGET_BLOCK : resolves
```

Formats and [JSON Schemas](../schemas/README.md) define proposed structures. Metadata is canonical UTF-8 JSON; wide integers/rationals use decimal strings. Validation checks identity, version, references and semantic bounds before selection.

## Publication and retained state

Construct candidate files in a controlled staging directory, complete and verify manifest hashes/lengths, flush data and directory metadata where supported, then atomically select one complete generation. Readers pin selected immutable artifacts. Failed/cancelled jobs preserve the previous selection and expose their actual status.

Pin-aware cleanup follows selected manifests and active runs. Reports and counterexamples are separate from regenerable templates. A checksum proves byte identity, not semantic correctness or universal hardware durability.
