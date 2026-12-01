# Product and software requirements

Lay out a fictional Pune workshop report and explain why a line, table row or footnote moved to the next page. PageFoundry owns line breaking and pagination rather than delegating them to browser print or a word processor.

## Outcome and scope

Build a deterministic document layout engine that paginates structured content into an inspectable page model and SVG pages. A user changes a paragraph or table and sees exactly how line breaking, footnotes and cross references alter subsequent pages. Correctness requires complete content coverage, legal page breaks and stable pagination.

The full workflow imports a fictional report, validates styles and references, computes layout, resolves page references, checks the resulting pages and exports the final artifact.

Implement a document model, style resolver, bundled glyph metrics, line breaker, block layout engine, table layout, footnote allocator, pagination engine, reference resolver and page inspector. Output is an exact layout JSON plus SVG per page. It must not delegate pagination to browser print, a word processor or a PDF library.

The baseline supports Latin printable ASCII text, headings, paragraphs, explicit page breaks, fixed-size figure rectangles, tables, footnotes and page references. Use an original bundled vector glyph set with fixed advances so the engine and browser share the same metrics without external fonts. Exclude complex-script shaping, floating objects, automatic hyphenation, nested tables, arbitrary HTML/CSS and full DOCX compatibility.

## Functional requirements

| ID | Required behaviour |
| --- | --- |
| PF01 | Validate block IDs, style inheritance, figure dimensions, references and table spans before layout. The baseline permits no merged cells; reject them explicitly. |
| PF02 | Measure every glyph from bundled metrics. The layout JSON and SVG must use the same advances; host font availability cannot change pagination. |
| PF03 | Break paragraphs using the specified cost function. Support minimum widow and orphan line counts, keep-with-next and keep-together. If a required indivisible group exceeds an empty page, return BLOCK_TOO_LARGE. |
| PF04 | Place blocks within page content bounds with explicit before/after spacing. Document whether adjacent spacing collapses; baseline spacing adds both values. |
| PF05 | Allocate table rows and repeated headers deterministically. A header plus the minimum legal row fragment must fit on an empty page or fail with TABLE_FRAGMENT_TOO_LARGE. |
| PF06 | Tentatively place main text and callouts, reserve the corresponding footnote area, then backtrack overflowing lines and their callouts. Footnotes follow callout order. A removed callout releases its note allocation before retrying. |
| PF07 | Require monotonic progress when forming each page: consume at least one legal content fragment or return a specific oversize error. Prevent loops caused by keeps or footnote backtracking. |
| PF08 | Resolve page references after pagination using the reserved fixed-width boxes. Resolution cannot change line widths or trigger another pagination pass. |
| PF09 | Support incremental relayout by reusing pages before the earliest affected block. Reused pages must match a complete fresh layout byte for byte. A conservative full relayout is the correctness baseline. |
| PF10 | Publish page sets atomically. If layout is cancelled or validation fails, the previously selected complete document remains available. |

## Quality and workload

Use a generated 100-page report with 20 tables, 50 footnotes and 100 references. Target full layout below 30 seconds and relayout after an edit in the last ten pages below five seconds. Record page count, text size, layout time and SVG size. Cap a paragraph at 5,000 words and a document at 100,000 blocks by default.

Milestones are source and metric contracts; line breaking oracle; block pagination; tables and keeps; footnote backtracking; fixed-width references and incremental comparison; page inspector and evidence. The first slice paginates plain paragraphs into inspectable boxes. Completion requires all PF checks and a documented supported-format boundary.

The [shared contracts](../../shared/engineering-contracts.md) add offline operation, bounded resources, artifact versioning and honest evidence. Numbers above are proposed pass bars, not measured results.
