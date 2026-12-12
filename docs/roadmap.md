# Roadmap

The existing v0.2.0 CAP/SQLite application is the working baseline. The proposed system is a distributed TypeScript/Node.js inventory engine with escrowed reservation rights. None of the following engine milestones has been implemented.

## 1. Single-node durable journal and recovery

Start with a failing test that writes a complete acknowledged record, interrupts the next append at controlled byte offsets, restarts the node and checks the recovered state. Define record framing, integrity checking, acknowledgement and replay.

- Acknowledged operations survive process termination.
- Incomplete trailing writes do not apply partial effects.
- Unexpected corruption is reported, not silently discarded.
- The failing-first target covers every byte offset of a bounded representative record, using controlled split writes and process termination.

## 2. Local reservations and quota ledger

Model nonnegative rights per SKU, active reservations, release and durable request deduplication. Implement a deterministic reference model and a single-node coordinator. Each warehouse reserves locally from its own rights.

- A node cannot reserve more than its available quota.
- Identical retries at the owning node do not apply effects twice.
- A conflicting request ID is rejected and acknowledged effects survive replay.

## 3. Distributed quota transfer and message faults

Run warehouses as independent local Node.js processes, each owning its journal. Design and implement a quota-transfer protocol and a controllable localhost message layer. Establish how transfers are identified, persisted, retried and reconciled without creating spendable rights twice.

- Local reservations remain possible during partitions while local quota is sufficient.
- Lost, delayed and duplicated messages and crashes at transfer boundaries cannot inflate the global stock budget.
- An uncertain transfer may temporarily make rights unavailable; it must not be reclaimed unsafely.
- Once communication and crashed nodes recover, outstanding transfers should resolve under the documented retry and delivery assumptions.

## 4. Seeded invariant checker

Build a reproducible test harness and independent reference checker for interleaved reservations, releases, transfers, retries, network partitions, node crashes and torn writes. Record seeds and failing histories.

Target at least 1,000 scenarios, checking that acknowledged operations survive recovery, no reservation is applied twice, and total reserved stock never exceeds stock for any SKU. Include partitions and recovery, not only happy-path runs.

## 5. Fix failures and benchmark

Use counterexamples to refine the protocol. Benchmark synthetic workloads of 10 warehouses, 10,000 SKUs, 100,000 orders and 50 concurrent clients. Report actual throughput, latency, recovery duration and memory, with hardware and workload assumptions. These are proposed scale targets, not measured results.

The first approximately eight hours are intended to establish the single-node journal, begin local reservations and transfer work, and start the fault checker, as progress allows. The whole system is a multi-session project.

## Later milestones

- Incremental availability and backorder views, checked after each event against a full recomputation under the same observed event history.
- Multi-warehouse allocation planner, with deterministic priorities, costs and split-shipment trade-offs.
- Replace the legacy CAP API with a Node.js HTTP adapter; reuse appropriate pure TypeScript domain rules and regression tests. Avoid dual authoritative writes. Retire CAP and SQLite from the target runtime after the replacement is verified.
- Browser-based operations interface, only after the core engine is established.

## Scope and environment

The core runs multiple warehouse processes on one desktop, with one journal owner per node. Network faults are simulated locally. The initial stock budget is synthetic and fixed for each test; receipt, shipment and adjustment accounting can be introduced explicitly later. The scope excludes multi-host deployment, Byzantine faults, real customer data and hardware power-loss guarantees. Runtime uses the Node.js standard library; TypeScript tooling must be installed or made available offline. The old baseline still requires its existing npm dependencies.
