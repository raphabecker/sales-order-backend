# Proposed distributed escrow engine

Status: design direction only; not implemented. The existing CAP/SQLite application is the runnable baseline.

## Node model

Each warehouse is an independent local Node.js process with a separate append-only journal, reconstructed state and request history. The node owns a quota of reservation rights for each SKU and can spend those rights on local reservations without asking another node. A controllable localhost message layer is responsible for injecting network delays, loss, duplication and partitions. A parent test harness coordinates workloads and process failures; it must not become the production authority for quota or reservation decisions.

The engine is implemented in TypeScript without CAP or SQLite in its target runtime. The standard Node.js libraries supply filesystem, HTTP, child processes and testing primitives.

## Safety and progress requirements

For each SKU, total active reservations must never exceed the stock budget. Free spendable rights, outstanding reserved rights and rights temporarily in transit must account for the budget without double counting. The initial tests use a fixed synthetic stock budget; any future stock-changing operation must define how the budget changes.

Local requests must not spend rights held by another node. During a partition, a node with sufficient local quota can continue reserving. A node without quota may reject or defer a request. Unavailability of some rights is preferable to overselling.

Each node has durable request identity and transfer identity. Initial client retries must be routed to the original owning node; cross-node deduplication is a separate design question, not a guarantee assumed from local deduplication.

The transfer protocol is a central open engineering task. It must define ownership transitions, durable sender and receiver state, retry behavior and recovery of half-finished transfers. No timeout or duplicate delivery may create new spendable rights. Progress after communication is restored should be tested under explicit eventual-delivery and recovery assumptions. A permanent partition need not permit all transfers to complete.

## Single-node durability and recovery

Begin with one journal and one owner. Define a record format, sequence validation, incomplete-tail handling, acknowledgement boundary and deterministic replay. The node must not acknowledge a command until its effects and request identity are durably recorded under the tested filesystem contract.

The first failing test will use a parent process to interrupt a deliberately split append at controlled offsets of a bounded representative record, restart the node and compare recovered state with the acknowledged prefix. A complete unacknowledged operation may survive; replay and retries must not duplicate its effects. Process-kill tests do not establish hardware power-loss durability. A snapshot scheme is optional after journal replay is correct.

## Verification

Build an independent reference checker rather than reusing the engine's own accounting as the oracle. Check local nonnegative rights and global stock conservation over event histories and recovered state. Track acknowledged commands and unique reservation effects.

The seeded harness should exercise crashes before and after durable acknowledgement, incomplete writes, interrupted transfers, lost and duplicated messages, delayed delivery, partitions and client retries. Save failing seeds and enough history to reproduce violations.

Acceptance targets: at least 1,000 reproducible fault scenarios with zero lost acknowledged operations, zero duplicate reservation effects and zero stock conservation violations. Proposed scale: 10 warehouses, 10,000 SKUs, 100,000 orders and 50 concurrent clients. Report actual performance measurements rather than claiming these targets have already been achieved.

## Later work

Incremental availability views will be compared with a full reference recomputation over the same observed events; a partitioned node must not represent stale global information as guaranteed current availability. Allocation optimization and a web UI follow the distributed reservation core. The current CAP service remains a baseline until the new engine and its Node.js HTTP integration are verified.

Detailed protocol state transitions, record encoding and optimization choices are intentionally left open for implementation and evaluation.
