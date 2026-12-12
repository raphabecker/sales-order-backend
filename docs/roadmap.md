# Roadmap

The existing v0.2.0 backend is a functional baseline. The next major iteration will replace CAP and SQLite-based order consistency with a standalone TypeScript/Node.js multi-warehouse inventory allocation and recovery engine. The work below is proposed, not implemented. See [engine design](engine-design.md) for the initial protocol, invariants and test strategy.

## 1. Domain model and reference implementation

Define warehouse/SKU balances, orders, reservations, releases and partial fulfillment. Build a deterministic in-memory state machine and a simple independent reference model.

- Reject invalid transitions and negative balances.
- Verify that stock and order quantity invariants hold after generated command sequences.
- Preserve the existing pricing and cancellation semantics where applicable.

## 2. Multi-warehouse allocation algorithms

Implement a deterministic allocation planner that balances available stock, warehouse priority, fulfillment costs and split shipments. Compare a greedy baseline with a bounded search or another justified optimization approach. Define how infeasible orders and ties are handled.

- Never allocate more than available stock.
- Compare small cases against an exhaustive reference solver.
- Report allocation cost, split count, runtime and any optimality trade-offs.

## 3. Concurrent reservations and durable idempotency

Implement a command coordinator with one authoritative writer, bounded queuing and deterministic ordering. Concurrent HTTP clients submit commands to that writer. Validate and commit an entire multi-SKU reservation as one logical operation. Record request IDs and fingerprints with their effects.

- Competing reservations cannot oversell or partially commit.
- Replays return the original outcome without additional effects.
- Conflicting reuse of a request ID is rejected.
- Cancellation, expiration and fulfillment follow explicit quantity rules.

## 4. Event journal and crash recovery

Implement a local append-only journal using Node.js filesystem primitives, with framed checksummed records, monotonically increasing sequence numbers, durable acknowledgement and replay. Add versioned snapshots and safe checkpoint publication.

- Recover all acknowledged operations after process termination.
- Handle incomplete trailing records without accepting partial commands.
- Fail explicitly on unexpected internal corruption instead of silently dropping committed history.
- Recover identical state from journal replay and validated snapshot plus tail.

## 5. Fault injection, reference checking and benchmarks

Use seeded workloads, child-process termination at named commit/recovery boundaries and an independent reference reducer. Measure throughput, latency, memory and recovery duration on the actual desktop.

Proposed target workload: 10 warehouses, 10,000 SKUs, 100,000 orders and 50 concurrent submitting clients; 1,000 reproducible crash/recovery scenarios. These are initial acceptance targets, not benchmark results. Test recovery and load separately, then combine representative workloads. The required correctness result is zero invariant violations and zero lost acknowledged commands.

## 6. Replace CAP and integrate the engine

Expose a small Node.js HTTP API for catalog, orders, reservations, fulfillment and status. Reuse framework-independent TypeScript business rules and tests. Make the engine journal authoritative for inventory and order state; do not dual-write authoritative state to SQLite. Use synthetic seed data for migration tests. Remove CAP and obsolete SQLite dependencies once the replacement workflows pass regression tests.

The final engine should build and run with Node.js and TypeScript tooling without a GPU, Docker, external services or an external database. Any optional UI is secondary to the engine and its verification.

## Scope boundaries

The initial system has one engine process and one local journal owner. Concurrent writers are independent client requests, not independent processes writing the same file. Distributed consensus, multi-host replication, live customer systems and power-loss guarantees beyond the verified storage contract are outside the initial scope. All test data is synthetic.
