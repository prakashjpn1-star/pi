# Offline workbench design

Provide a source editor, diagnostics, AST view, control-flow/SSA view, optimization diff, bytecode listing and VM stepper. Highlight the current source span and register values. A comparison run shows interpreter, unoptimized VM and optimized VM outcomes side by side, with a saved input digest and configuration.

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
