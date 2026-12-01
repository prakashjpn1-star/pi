# Independent checks and acceptance

PC-A01 On a single idle link, independently calculate serialization plus propagation arrival times for one packet and a back-to-back packet train. Match exact nanoseconds.

PC-A02 Hand-check queue overflow, equal-time arrivals, link failure mid-transmission and a failure exactly at completion time using the defined phase order.

PC-A03 Independently assert packet-state conservation after every event on 200 generated small scenarios. No packet is simultaneously delivered and dropped.

PC-A04 Compare deficit round robin output with a separate round-by-round scheduler. Check persistent service for several eligible flows and packets larger than one quantum.

PC-A05 Introduce loss, duplicate packets and late ACKs. Application bytes match the generated source exactly once, and obsolete timers have no effect.

PC-A06 Save and resume at 20 different event boundaries. Final state, counters, delivered bytes and event digest equal uninterrupted execution.

PC-A07 Run to a short horizon with unfinished flows. The result is HORIZON_REACHED, with remaining work explicit; cancellation cannot publish COMPLETED.

## Oracle and test layers

A 1,000-byte payload plus 40-byte header over 1 Mbit/s serializes in 8,320,000 ns. With 1,000,000 ns propagation, arrivals are 9,320,000 ns and 17,640,000 ns for two back-to-back packets.

Unit fixtures establish exact semantics. Integration tests exercise publication, immutable pins and failure boundaries. Independent generated comparisons use the source’s exact case counts. Browser tests demonstrate one complete and one interrupted/error journey offline. Benchmarks use frozen input, five measured runs and median, with resource failures retained.

Every requirement maps to a check in [traceability](traceability.md). Passing-looking screenshots, UI labels and generated report templates are not evidence. All execution outcomes remain NOT RUN.
