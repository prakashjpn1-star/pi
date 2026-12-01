# Acceptance execution report

Implementation: NOT STARTED. Tests/benchmarks: NOT RUN.

| ID | Required evidence | Outcome | Evidence path |
| --- | --- | --- | --- |
| PC-A01 | On a single idle link, independently calculate serialization plus propagation arrival times for one packet and a back-to-back packet train. Match exact nanoseconds. | NOT RUN | None |
| PC-A02 | Hand-check queue overflow, equal-time arrivals, link failure mid-transmission and a failure exactly at completion time using the defined phase order. | NOT RUN | None |
| PC-A03 | Independently assert packet-state conservation after every event on 200 generated small scenarios. No packet is simultaneously delivered and dropped. | NOT RUN | None |
| PC-A04 | Compare deficit round robin output with a separate round-by-round scheduler. Check persistent service for several eligible flows and packets larger than one quantum. | NOT RUN | None |
| PC-A05 | Introduce loss, duplicate packets and late ACKs. Application bytes match the generated source exactly once, and obsolete timers have no effect. | NOT RUN | None |
| PC-A06 | Save and resume at 20 different event boundaries. Final state, counters, delivered bytes and event digest equal uninterrupted execution. | NOT RUN | None |
| PC-A07 | Run to a short horizon with unfinished flows. The result is HORIZON_REACHED, with remaining work explicit; cancellation cannot publish COMPLETED. | NOT RUN | None |

Record actual seed, code/config/input identity, commands, machine/interpreter, checker outcomes, raw failures, resource samples and five-run measurements. Incomplete/limited/inconclusive outcomes remain explicit. This report must not be overwritten by template regeneration after tests begin.
