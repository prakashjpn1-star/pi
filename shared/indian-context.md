# Indian English and fictional fixture conventions

Write as an engineer explaining the work to a colleague in India: clear Indian English, specific verbs and ordinary examples. Use catalogue, colour, licence, programme and cancelled where appropriate. Avoid forced slang, stereotypes and invented personal experience.

Use fictional examples such as a Pune workshop, a Mysuru training timetable, a Kochi library note and a generated site plan. These are labels for test data, not real establishments or people. Do not introduce Aadhaar/PAN numbers, contact details, banking data, employee records or actual travel histories.

Human-facing dates may say 1 December 2026. Machine dates use ISO 8601 and explicit units; time-zone displays use Asia/Kolkata when relevant. Packet simulation uses nanoseconds, not local wall time.

Technical scope is unchanged by localisation: PageFoundry supports printable ASCII only; CinderVM has no guest strings; LexiShard emits ASCII alphanumeric tokens after Unicode normalisation. Hindi or other Indian-language shaping/search is not implied. Canonical expected outputs and source examples remain exact, even when their labels are general rather than Indian.
