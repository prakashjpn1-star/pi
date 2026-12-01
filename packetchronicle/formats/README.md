# Simulated time packets and checkpoints

Time and event sequence use nonnegative exact integers, encoded as decimal strings when outside JavaScript-safe range. Wire bytes include 40-byte DATA/ACK headers. Serialization is ceil(bits*1e9/bandwidth); queues count waiting bytes only, with one in-service packet separate.

Event order is (time,phase,sequence): topology=0, completion=1, arrival=2, timer=3, app-send=4. Same-time events cannot move to an earlier phase. Link-down at exact completion time wins and invalidates the old service generation; already completed packets in propagation stay there.

Packet state is one of waiting/transmitting/propagating/delivered/dropped, with byte-range and retransmission lineage. Receivers deliver contiguous application bytes once; duplicate DATA still generates the cumulative ACK. Out-of-order buffer caps/drop reasons and reverse-route capacity remain explicit. Timer generations reject obsolete retries.

Checkpoint only between event executions. Serialize the pending event heap as typed records (not Python callbacks), PRNG state for every loss source, sequence allocator, link queues/service/deficits, packets, ACK/receive ranges, congestion credits and timer generations. Format/runtime versions must match. Trace limits affect recorded detail only, not simulated state.

The full engine is in-memory simulation. The browser’s loopback control HTTP is unrelated to simulated links and must not be described as generated network traffic.
