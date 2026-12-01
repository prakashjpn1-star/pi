# Integer layout metrics and page sets

One unit is 1/100 point. Input is printable ASCII; glyph metrics and original vector outlines are bundled runtime deliverables. Proposed initial advance is 600/1000 em with deterministic integer rounding (font_size_units*600+500)//1000, shared by JSON and SVG. The example body advance is 1,200 units; its width is 20,000 so every example paragraph stays one line. No host font determines layout.

DP line breaking minimises squared unused width, final line zero penalty, with lexicographically earlier break sequence on ties. Breaking spaces remain in source coverage without trailing paint. Paragraph source runs identify text code-point ranges; declared reference/callout boxes are explicit objects. Alignment is left/right/centre; justification and hyphenation are excluded.

Keep/widow/orphan rules, additive spacing, row line-grid splitting and nonsplitting footnotes affect pagination. Repeated table headers are marked repetitions rather than duplicated source coverage. Remove note reservations when a callout moves. Every page consumes a legal fragment or raises a specific oversize error.

Page references reserve four digit advances before line breaking and right-align resolution without relayout. Reject >9,999 pages. Output pages record boxes, source ranges, table fragments, notes/references and metrics/source/style digests. Publish one complete JSON/SVG page-set manifest; SVG is generated from the page model, not browser print. Incremental reuse must match fresh full layout byte for byte.
