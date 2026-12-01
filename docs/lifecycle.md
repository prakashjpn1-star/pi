# Shared run lifecycle

A local controller owns admission, operation identity and cancellation. Each engine owns its domain result. A process finishing successfully cannot turn LIMIT, an incomplete proof or a simulation horizon into a successful domain answer.

```mermaid
stateDiagram-v2
    [*] --> VALIDATING
    VALIDATING --> REJECTED: invalid input or unsupported version
    VALIDATING --> ADMITTED: immutable revision accepted
    ADMITTED --> RUNNING: worker slot available
    ADMITTED --> CANCELLED: cancelled before start
    RUNNING --> CHECKING: complete candidate
    RUNNING --> LIMIT: budget reached
    RUNNING --> CANCELLED: safe cancellation point
    RUNNING --> FAILED: engine or storage error
    RUNNING --> INTERRUPTED: worker process lost
    CHECKING --> FAILED: independent discrepancy
    CHECKING --> PUBLISHING: verified result
    PUBLISHING --> FAILED: manifest or selection failure
    PUBLISHING --> COMPLETE: atomically selected
    COMPLETE --> [*]
```

A domain result such as ConstraintHarbor UNSAT may be a valid completed result only with its required proof. A verified feasible incumbent can be attached to LIMIT without changing that termination reason. Read-only inspection and validation need not create a selected artifact.

For concurrent readers, pin a selected immutable manifest before computation and release the pin afterwards. Writers stage under their run ID, verify every file, flush supported metadata and select under the publication lock. Recovery never infers selection from a temporary filename. Collector planning and deletion use the same live-owner and pin boundary.
