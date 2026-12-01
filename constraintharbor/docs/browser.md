# Offline workbench design

Show a model editor, variable domains, current decision stack, propagation reasons and the objective history. The user can step through a saved trace without rerunning search. Display SAT, UNSAT, OPTIMAL, LIMIT and CANCELLED as different outcomes. Conflict views name the original constraints and show the assignments that violate them when available.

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
