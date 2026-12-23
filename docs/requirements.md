# Software requirements

**Status:** Proposed — subject to discovery review

Priority: **Must** = required for MVP; **Should** = desirable after the core workflow is reliable.

## Functional requirements

| ID | Priority | Requirement | Acceptance criteria |
| --- | --- | --- | --- |
| FR-01 | Must | Sign in and authorize actions by role | Anonymous access is denied; permissions are enforced on the server; users cannot change their own roles. |
| FR-02 | Must | Manage catalog items with a unique SKU | Duplicate SKUs are rejected; inactive items cannot be added to new orders. |
| FR-03 | Must | Record inventory receipts and adjustments | A valid receipt increases on-hand stock; a negative adjustment cannot reduce on-hand stock below reserved stock; each change has a reason and actor. |
| FR-04 | Must | Define a bill of materials for a finished item | Each input is a valid active item with a positive quantity; duplicate inputs are rejected. |
| FR-05 | Must | Create a draft production order | A positive quantity and valid BOM are required; the material requirements are captured for the order. |
| FR-06 | Must | Reserve all required materials | If every material is available, all reservations commit; otherwise nothing changes and the response identifies shortages. |
| FR-07 | Must | Start a reserved order | Only a reserved order may enter production; starting does not reserve or consume materials again. |
| FR-08 | Must | Complete work orders | Only an in-progress order may complete; input consumption, reservation release, finished stock receipt, and order state change commit together. |
| FR-09 | Must | Cancel draft or reserved orders | Reserved materials are released exactly once; invalid state transitions are rejected. |
| FR-10 | Must | Review stock and order history | Authorized users can filter stock movements and orders by item, state, date, and reference; list endpoints paginate results. |
| FR-11 | Should | Show operational dashboard | Display stock availability, shortages, and counts of open orders, with empty and loading states. |

## Business rules

- BR-01: Available quantity = on-hand quantity − reserved quantity; neither may be negative.
- BR-02: Reserved quantity must never exceed on-hand quantity.
- BR-03: Reservation and completion operations are atomic across every affected item.
- BR-04: State transitions are validated server-side.
- BR-05: Duplicate requests with the same idempotency key and payload return the prior outcome without repeating mutations. A reused key with a different payload is rejected.
- BR-06: Inventory corrections are recorded as movements; historical movements are not edited or deleted by ordinary users.
- BR-07: Work orders retain a snapshot of their material requirements so later BOM edits do not change existing orders.

## Non-functional requirements

| ID | Requirement | Verification |
| --- | --- | --- |
| NFR-01 | Consistency | Integration tests against PostgreSQL cover concurrent reservations and transactional rollback. |
| NFR-02 | Security | Passwords are hashed using a vetted library; API access is checked per operation; secrets are excluded from version control. |
| NFR-03 | Maintainability | Domain rules have focused tests; modules expose explicit interfaces; significant decisions are recorded in ADRs. |
| NFR-04 | Operability | Application provides health checks, structured logs, and correlation IDs; logs exclude credentials and secrets. |
| NFR-05 | Usability | Core workflows provide actionable errors, keyboard-accessible controls, and responsive layouts. |
| NFR-06 | Performance | Benchmarks report latency and throughput for a documented dataset and environment; thresholds will be set after baseline testing. |
| NFR-07 | Reproducibility | CI runs build, lint, unit tests, and database integration tests; local setup is documented. |

## First acceptance scenario

Given 5 available units of raw material A, two concurrent orders each request 4 units. Exactly one reservation succeeds, the other reports insufficient availability, and the final quantities are 5 on hand, 4 reserved, and 1 available. Repeating the successful mutation with the same idempotency key does not reserve more stock.

## Open decisions

Authentication/session approach, exact permissions, unit-of-measure policy, stock adjustment approval, and behavior for cancellation after production has started require validation before implementation.
