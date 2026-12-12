# Roadmap

Version 0.2.0 provides an order workflow with transactional stock updates, cancellation, audit history and optional durable local SQLite storage. This roadmap describes proposed work, not implemented features or a fixed delivery commitment. Each iteration should preserve existing behavior and include automated regression and failure-case tests.

## Local development track

The following increments are intended to run against the local API and SQLite without external accounts, cloud services or Docker. Exact priorities and domain policies can be refined before implementation.

### 1. Durable request idempotency

Introduce a client-supplied idempotency key scoped to the appropriate operation and caller. Persist a request fingerprint and order reference within the same transaction as order creation. Decide how to handle concurrent duplicates and retryable failures.

Acceptance criteria:

- Replaying an identical request returns the original order without reserving more stock or duplicating audit events.
- Reusing a key with a different payload returns a conflict.
- Simultaneous requests with the same key produce at most one order.
- Retries after a lost response or process restart preserve the original result.

### 2. Inventory movement ledger

Introduce explicit stock receipts, adjustments, reservations and releases with movement reasons and references. Define on-hand, reserved and available quantities before changing the existing stock representation. Consider warehouse-level allocation after single-location reconciliation is established.

Acceptance criteria:

- Inventory movements and affected balances are committed atomically.
- Available stock cannot become negative through valid operations.
- Ledger totals reconcile with stored balances after ordering, cancellation, adjustments and restart.
- Failed operations leave neither orphaned movements nor partial balance changes.

### 3. Order lifecycle and fulfillment

Extend the current OPEN/CANCELLED lifecycle with explicit fulfillment states. Define valid transitions and quantity-level behavior for partial shipments, outstanding quantities and cancellation of unfulfilled items. Decide how returns and multiple fulfillment locations should fit into later iterations.

Acceptance criteria:

- Invalid state transitions and over-fulfillment are rejected.
- Partial fulfillment preserves the relationship between ordered, fulfilled and outstanding quantities.
- Cancellation releases only eligible unfulfilled reservations, exactly once.
- Concurrent fulfillment and cancellation preserve inventory, order and audit consistency.

### 4. Operations interface

Build a browser-based customer and catalog search, order entry, fulfillment and inventory view against the existing OData API. Keep the backend authoritative for pricing, permissions and state transitions.

Acceptance criteria:

- A user can create an order, inspect its server-calculated total and follow its lifecycle.
- Validation errors, inventory conflicts and stale versions are visible and actionable.
- The UI does not bypass API permissions or require external services.
- Core workflows are keyboard-accessible and covered by reproducible tests.

### 5. Verification and local observability

Extend domain and HTTP integration tests alongside every increment. Add deterministic generated input cases and invariant checks for inventory conservation, money calculations, idempotency and order quantities. Exercise failure rollback, restart recovery and competing requests. Add local structured logs and operational counters without storing credentials or customer profiles.

Acceptance criteria:

- The existing typecheck, test and build commands remain reproducible.
- New workflows have successful, invalid, concurrent and rollback test cases where applicable.
- Persistent state survives restarts and reconciles against its history.
- Any reported performance measurements describe the actual local test environment.

## Future infrastructure track

These items are separate from the self-contained local workflow and require additional environment preparation.

- **Database and migrations:** add PostgreSQL support, repeatable migrations and seeds, cross-process concurrency verification and backup/restore tests.
- **Production identity and organization boundaries:** define organization and record ownership policies, then implement and test OIDC integration using an appropriate approved environment.
- **Delivery and observability:** configure deployment, secret injection, database readiness and operational metrics after the storage and identity decisions are complete.

Production deployment, real customer integrations and real personal or financial data are not required for the local project.
