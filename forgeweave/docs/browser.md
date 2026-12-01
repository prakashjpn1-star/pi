# Offline workbench design

Show the dependency graph, each action's current state and an artifact file browser. Selecting an action compares its current key inputs against the previous selected run. The user can preview a change, run a build, cancel it, inspect a failure and retry from the same frozen snapshot. Large graph rendering may collapse groups but cannot hide failed descendants in the status summary.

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
