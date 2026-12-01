# PageFoundry original requirements

## Purpose and end state

Build a deterministic document layout engine that paginates structured content into an inspectable page model and SVG pages. A user changes a paragraph or table and sees exactly how line breaking, footnotes and cross references alter subsequent pages. Correctness requires complete content coverage, legal page breaks and stable pagination.

This brings the state and algorithm discipline of the earlier systems projects into publishing software. The full workflow imports a fictional report, validates styles and references, computes layout, resolves page references, checks the resulting pages and exports the final artifact.

## Scope and components

Implement a document model, style resolver, bundled glyph metrics, line breaker, block layout engine, table layout, footnote allocator, pagination engine, reference resolver and page inspector. Output is an exact layout JSON plus SVG per page. It must not delegate pagination to browser print, a word processor or a PDF library.

The baseline supports Latin printable ASCII text, headings, paragraphs, explicit page breaks, fixed-size figure rectangles, tables, footnotes and page references. Use an original bundled vector glyph set with fixed advances so the engine and browser share the same metrics without external fonts. Exclude complex-script shaping, floating objects, automatic hyphenation, nested tables, arbitrary HTML/CSS and full DOCX compatibility.

## Input and layout contracts

Version 1 input contains document_id, page geometry, named styles and ordered blocks with stable IDs. Use integer layout units, 1/100 of a point. Styles define font size, line spacing, margins, text alignment and paragraph controls. All metrics and break calculations use integer units. Source text offsets are code-point offsets in the supported ASCII subset.

Each output page contains numbered content boxes, text lines with source ranges, table fragments, footnote boxes and reference resolutions. Store a digest of the source, resolved styles and glyph metrics. Every source text range appears exactly once in the main flow, excluding declared references and repeated table headers. Truncated content is never a successful layout.

Line breaking uses dynamic programming over legal spaces to minimize the sum of squared unused line widths, with zero penalty on the final paragraph line. Ties choose the earlier break. Preserve multiple spaces through explicitly defined advance widths; legal breaks consume the breaking space. The line source range includes consumed spaces, which are recorded without painting at line end, so coverage remains exact. An unbreakable token wider than the content box returns UNBREAKABLE_TEXT. Justification is outside baseline scope.

Tables have declared column widths; rows can split only at line boundaries shared by their cells. Repeat the header on subsequent pages. Footnotes stay on the same page as their callout and do not split. A callout block with a note that cannot fit on an otherwise empty page returns FOOTNOTE_TOO_LARGE. Page references reserve the width of four digits; right-align the resolved number within that fixed-width box and reject more than 9,999 pages.

Proposed CLI contracts are pagefoundry validate, layout, verify, inspect-page and export-svg.

## Small reference example

Use a content box 6,000 units high with zero block spacing and three one-line paragraphs of height 2,000 each. A footnote callout in the third paragraph has a note of height 1,000 including its separator. The third paragraph and note move to page 2; page 1 retains the first two paragraphs. A page reference to the third paragraph resolves to 2 without changing its reserved width.

## Functional requirements

PF01 Validate block IDs, style inheritance, figure dimensions, references and table spans before layout. The baseline permits no merged cells; reject them explicitly.

PF02 Measure every glyph from bundled metrics. The layout JSON and SVG must use the same advances; host font availability cannot change pagination.

PF03 Break paragraphs using the specified cost function. Support minimum widow and orphan line counts, keep-with-next and keep-together. If a required indivisible group exceeds an empty page, return BLOCK_TOO_LARGE.

PF04 Place blocks within page content bounds with explicit before/after spacing. Document whether adjacent spacing collapses; baseline spacing adds both values.

PF05 Allocate table rows and repeated headers deterministically. A header plus the minimum legal row fragment must fit on an empty page or fail with TABLE_FRAGMENT_TOO_LARGE.

PF06 Tentatively place main text and callouts, reserve the corresponding footnote area, then backtrack overflowing lines and their callouts. Footnotes follow callout order. A removed callout releases its note allocation before retrying.

PF07 Require monotonic progress when forming each page: consume at least one legal content fragment or return a specific oversize error. Prevent loops caused by keeps or footnote backtracking.

PF08 Resolve page references after pagination using the reserved fixed-width boxes. Resolution cannot change line widths or trigger another pagination pass.

PF09 Support incremental relayout by reusing pages before the earliest affected block. Reused pages must match a complete fresh layout byte for byte. A conservative full relayout is the correctness baseline.

PF10 Publish page sets atomically. If layout is cancelled or validation fails, the previously selected complete document remains available.

## Workbench and operator flow

Provide a source tree, style editor, page thumbnails and a box inspector. Selecting a line highlights its source range, width and break cost. Show why a paragraph or table fragment moved to the next page. The user can edit content, compare page digests and inspect footnote reservations and repeated headers.

## Acceptance and failure checks

PF-A01 Compare line breaks for 200 short paragraphs against an independent exhaustive break enumerator using the exact cost and tie rules.

PF-A02 Hand-check fixtures for a widow, orphan, chained keeps, oversized figure, long token, repeated table header and a row split across pages.

PF-A03 Build cases where adding a footnote moves its callout and changes the note set. All accepted layouts must terminate with correct callout/note page equality.

PF-A04 Independently verify source coverage, no overlapping boxes, page bounds, baseline spacing, table continuation and reference page numbers.

PF-A05 Repeat on the same source and metrics; canonical layout JSON must be byte-identical. Browser zoom cannot alter layout data.

PF-A06 Apply 100 seeded edits to an original document. Incremental output must match full relayout, including references and table fragments.

PF-A07 Cancel export and terminate page-set publication. Reopening must never combine pages from different layout generations.

## Resource targets and milestones

Use a generated 100-page report with 20 tables, 50 footnotes and 100 references. Target full layout below 30 seconds and relayout after an edit in the last ten pages below five seconds. Record page count, text size, layout time and SVG size. Cap a paragraph at 5,000 words and a document at 100,000 blocks by default.

Milestones are source and metric contracts; line breaking oracle; block pagination; tables and keeps; footnote backtracking; fixed-width references and incremental comparison; page inspector and evidence. The first slice paginates plain paragraphs into inspectable boxes. Completion requires all PF checks and a documented supported-format boundary.

The [shared original clauses](../../docs/source/requirements-extract.md) apply as well.
