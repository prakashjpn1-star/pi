# Offline workbench design

Provide corpus import, generation selection, a query editor, ranked results and normalized-body highlighting. A result panel shows why a document matched and how its score was calculated. The user can update or delete a document, open a new generation and compare it with a pinned previous generation.

```mermaid
flowchart LR
    Page["HTML forms and bounded inspectors"] --> Client["Versioned request and status client"]
    Client --> API["Shared application services"]
    API --> Worker["Engine process"]
    Worker --> Artifact["Confirmed result and evidence"]
    Artifact --> Page
```

Use index.html, styles.css and small API/state/view modules. Long jobs run outside the browser/controller with bounded progress polling. Refresh reconnects to the existing run, not a new computation. Imported content is escaped text.

Keyboard controls, labels, loading/empty/stale/error states and visible complete/interrupted/invalid distinctions are mandatory. Rendered graphs/maps/pages may simplify for inspection but cannot change authoritative data. Fictional Indian examples follow the [shared conventions](../../shared/indian-context.md); unsupported scripts/language features remain clearly labelled.
