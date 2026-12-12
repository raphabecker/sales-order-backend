# Proposed engine design

Status: design proposal; not implemented. The current CAP/SQLite backend remains the runnable baseline.

## Architecture and ownership

A Node.js HTTP adapter will submit commands to a standalone TypeScript engine. A planner computes candidate allocations, a command coordinator serializes authoritative state changes, and a reducer reconstructs warehouse balances, order state and the idempotency index from events. The filesystem journal is the source of truth; snapshots and query views are derived state.

Initially there is one engine process and one journal owner. Up to 50 client requests may compete concurrently, but file appends and commit decisions are serialized. This makes the concurrency and durability rules explicit without claiming a distributed storage engine. The API will be replaced after engine verification; CAP and SQLite will then be removed from the target runtime.

## Allocation and inventory model

For each warehouse and SKU, on-hand, reserved and available quantities are nonnegative integers, and available equals on-hand minus reserved. A reservation changes reserved and available, while fulfillment decreases both on-hand and the reservation. Releases and cancellation affect only outstanding reservations. For an accepted order line, ordered quantity equals fulfilled plus cancelled plus outstanding quantity; outstanding quantity may be reserved or awaiting allocation if the chosen policy permits it.

The proposed planner starts with a deterministic greedy baseline and compares it with bounded optimization on representative workloads. The objective should explicitly account for per-unit fulfillment costs, shipment count and warehouse priorities, with deterministic tie-breaking. Small inputs can be checked against exhaustive enumeration. Larger cases should report the cost and runtime trade-off rather than claim global optimality without evidence. The initial policy may reject orders that cannot be fully reserved; backorders can be considered separately.

## Command and commit protocol

1. Receive a command with a unique request ID and canonical payload fingerprint.
2. Under the coordinator's ordering discipline, check the existing idempotency record and validate the command against committed state.
3. Compute the complete event batch for the command without publishing partial effects.
4. Append one framed record containing the batch, sequence number, request ID, fingerprint and replayable result. Handle short writes and explicitly synchronize the journal before acknowledging durability.
5. Apply the committed record to in-memory state and return its result. If an append/sync outcome is uncertain, stop accepting mutations until recovery resolves the journal state.

This journal is itself the write-ahead record, not an independent second log requiring another atomic commit. A crash after persistence but before acknowledgement is resolved by retrying the same request ID. A complete unacknowledged operation may survive; acknowledged operations must survive under the tested process-crash and filesystem contract. An identical retry returns the stored result; a conflicting payload is rejected.

## Recovery and snapshots

A record format should specify lengths, version, sequence and checksum. Recovery validates the sequence and record integrity, discards only a demonstrably incomplete trailing record, and fails closed on unexpected corruption. Replay must not depend on wall-clock time or random IDs that were not recorded in committed events.

Snapshots include the schema version, last applied sequence, integrity metadata, balances, order state and idempotency records. Write a temporary snapshot, synchronize it, publish it with an atomic rename and synchronize directory metadata where supported. Preserve the journal and previous valid snapshot until recovery has been verified. Start with no journal compaction; add safe segment retirement only if needed.

Process-kill tests do not establish hardware power-loss durability. The engine will document filesystem assumptions and platform limitations; no multi-process journal writes are supported in the initial scope.

## Verification and success criteria

- Check stock conservation, nonnegative available quantities, reservation uniqueness, order quantity accounting and acknowledged-command survival using an independent reference model.
- Exercise simultaneous overlapping reservations, cancellations, fulfillment and retries with identical and conflicting IDs.
- Use a parent test runner to terminate child engine processes at deterministic seeded points: before append, during a deliberately split write, before/after synchronization, before response and during snapshot publication. Restart and compare journal-derived state to the expected committed outcomes. Separately inject short writes and I/O errors; do not treat a killed process as proof of power-loss behavior.
- Run a proposed 1,000 crash/recovery scenarios, with zero acknowledged-command loss and zero invariant violations.
- Benchmark a synthetic workload of 10 warehouses, 10,000 SKUs, 100,000 orders and 50 concurrent client writers, reporting throughput, p50/p95/p99 latency, memory and recovery time. These are unmeasured initial targets subject to the available desktop. Record any adjustment and its rationale.
- Compare allocation quality with a greedy baseline and exact small-instance oracle. Define cost and split penalties before measuring.

## Integration boundaries

Keep the existing domain pricing rules where useful, with regression tests. The replacement API will expose command results and query views without using CAP to coordinate consistency. Seed or import only synthetic data. Avoid dual writes to two authoritative stores. The target engine uses Node.js filesystem, HTTP, crypto and test primitives; TypeScript compilation tooling must be available in the offline environment. The existing baseline still requires its current npm dependencies.
