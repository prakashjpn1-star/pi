# Architecture decisions

## ADR 1 Offline reference stack

Python 3.11+ standard library is the shared reference. Core modules use their own algorithms; json/hashlib/pathlib/heapq/fractions/sqlite3 may provide only the primitive roles explicitly permitted. Exact interpreter and available offline test tools require inventory before implementation. Plain HTML/CSS/JavaScript and optional original SVG provide the workbench.

## ADR 2 Algorithm and state boundary

This engine sends no network packets and performs no discovery or security modelling. Simulation time, phase and sequence—not animation speed or wall time—determine causality.

### Integer time phases and deterministic event heap

Phase order is topology change, tx completion, arrival, timer, application send. Positive packet serialization is at least one nanosecond. Zero-delay operations must respect phase order; no callback can schedule into the simulated past.

### Serialization propagation failure and packet accounting

The topology phase wins against a same-time completion. Cancelled completion events carry service generation so a dropped packet cannot later also arrive. Every packet has one state: waiting, transmitting, propagating, delivered or dropped.

### FIFO and persistent deficit round robin

A packet larger than one quantum must eventually transmit. Scheduler rounds are internal finite work, not fake elapsed network time; use a work guard/large-round jump that preserves exact round semantics rather than a spinning event loop.

### Reliable byte streams ACKs congestion and timers

Initial cwnd is four and maximum 64. Duplicate ACKs do not fast retransmit. The proposed fixed RTO is 50 ms; ACK progress rearms from the oldest outstanding segment’s last-send time, with expired rearm scheduled at a legal next nanosecond. This is an educational protocol, not TCP certification.

### Complete checkpoint resume and honest outcomes

Trace-size truncation is declared and does not change simulation state. Completion requires required flows and relevant packet/timer work to settle; a horizon with pending work is not success.

## ADR 3 Immutable artifacts and honest status

Canonical metadata, schema version, input digest, implementation version/config and seed identify each run. A temporary artifact is not a selected result. Flush complete files and directory metadata where supported, validate all manifest hashes, then atomically select; document process-crash versus hardware guarantees. Reports retain raw failures, limits and inconclusive checks.

## Open implementation gates

Pin configured count/byte limits, test exact parser/format compatibility and measure the supplied desktop. Original fixtures, checker code and actual performance remain implementation work. These gates cannot be replaced by a polished workbench or a rewritten proposal.
