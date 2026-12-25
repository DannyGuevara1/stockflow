# Product brief

**Status:** Proposed for scope review (not yet approved)  
**Version:** 0.2 — 2026-12-25  
**Tracking:** [M0 scope review](https://github.com/DannyGuevara1/stockflow/issues/1)

## Problem

Small manufacturers may track stock, material consumption, and production orders in separate spreadsheets. This can make it difficult to determine whether an order can be manufactured, prevent duplicate material allocations, reconcile differences between recorded and physical inventory, or identify responsibility for changes.

StockFlow is intended to provide one reliable source of operational inventory and production information. The initial release is a portfolio demonstration with fictional manufacturing data, not a validated production deployment.

## Target users and workflows

| Persona | Primary objective | Representative workflow |
| --- | --- | --- |
| Administrator | Manage access and configure the catalog | Provision a user, assign a role, define an item or BOM, and deactivate obsolete items. |
| Inventory operator | Keep recorded quantities accurate | Receive material, inspect available versus reserved quantity, and record a reasoned correction. |
| Production planner | Execute feasible work orders | Create an order, inspect demand, reserve materials, start production, and complete or cancel when allowed. |
| Read-only viewer | Understand the operational state | Inspect stock availability, work order status, and relevant inventory history without changing data. |

These personas are initial hypotheses, not findings from customer interviews. The precise operation-level permission matrix and adjustment authorization policy are tracked in [issue #3](https://github.com/DannyGuevara1/stockflow/issues/3).

## MVP scope

- One organization and one warehouse; no tenant or location separation.
- Discrete manufacturing using positive whole-unit quantities for orders, BOM lines, receipts and reservations; signed whole-unit changes for inventory corrections.
- A catalog of raw materials and finished products, with a single-level BOM for each manufactured product. Nested assemblies and recursive requirements are excluded.
- Work orders with immutable material requirements captured at creation.
- All-or-nothing material reservation, explicit start, full completion, and cancellation before start.
- Server-side role-based access, immutable physical stock movements, traceable reservations, and an audit trail.
- A responsive web interface through which staff can run the core operational workflow. A summary dashboard is desirable once that workflow is reliable (FR-11).

## Example: fictional keyboard manufacturing

An operator receives 10 cases, 10 PCBs, and 750 switches. The planner creates an order to manufacture 10 keyboards. The BOM requires one case, one PCB, and 75 switches per finished unit.

| Event | Cases on hand / reserved | PCBs on hand / reserved | Switches on hand / reserved | Finished keyboards on hand |
| --- | ---: | ---: | ---: | ---: |
| Receive inputs | 10 / 0 | 10 / 0 | 750 / 0 | 0 |
| Create draft order | 10 / 0 | 10 / 0 | 750 / 0 | 0 |
| Reserve materials | 10 / 10 | 10 / 10 | 750 / 750 | 0 |
| Start production | 10 / 10 | 10 / 10 | 750 / 750 | 0 |
| Complete production | 0 / 0 | 0 / 0 | 0 / 0 | 10 |

Available quantity is on-hand minus reserved. A reservation is a commitment, not a physical stock movement; the MVP records consumption when the order completes. Completion and every related inventory change must succeed or fail as one operation.

Alternative outcomes:

- If only 749 switches are available, reservation fails; all balances and the draft order remain unchanged.
- If the order is cancelled after reservation but before start, all reservations are released exactly once; physical stock is unchanged.
- If two orders compete for limited stock, only reservations supported by available stock may succeed.
- A repeated completion request must neither consume materials again nor add finished stock again.

## Non-goals

Billing, payments, procurement automation, multi-warehouse transfers, customer order management, predictive forecasting, AI, microservices, production scheduling optimization, fractional units and unit conversions, multi-level BOMs, partial completion, scrap/rework accounting, and cancellation or reversal after production starts are out of scope for the first release.

## Success criteria

- Two concurrent reservation requests cannot allocate more stock than is physically recorded.
- A failed multi-material reservation leaves all stock balances unchanged.
- Completing an order consumes reserved inputs and adds finished goods as one atomic operation.
- Authorized users can trace stock changes to their actor, timestamp, reason, and reference.
- A new developer can run the eventual application and automated tests using documented setup instructions.
- A reviewer can execute the fictional receiving-to-completion scenario and inspect the resulting balances and history.

These are intended acceptance outcomes, not evidence of implemented features.

## Discovery decisions proposed for review

| Question | Proposed MVP decision and rationale |
| --- | --- |
| Are raw materials always counted in whole units? | Support discrete integer counts only. Weight, length and unit conversion are deferred; the target demonstration uses countable components. |
| Can work orders complete partially? | No. One work order is fulfilled in full or remains in progress. Smaller independent orders can be planned before work starts; partial completion is deferred. |
| How are damaged components and discrepancies handled? | Before reservation, use an authorized, reasoned stock adjustment. A negative adjustment must not lower on-hand below reserved. Before start, a reserved order may be cancelled to release its reservation, then stock can be corrected and a new order planned. Damage discovered after start is an unsupported exception: do not falsely complete an order or bypass invariants; keep the order unresolved and reconcile the exception outside the MVP. A dedicated recovery workflow is deferred and is necessary before relying on the software for real production. |
| When are reserved materials consumed? | Completion, atomically with reservation release and receipt of finished output. Starting changes the order state only. This simplifies the demonstration but does not track real-time work-in-progress consumption. |
| Can a BOM change after an order is created? | Yes for future orders; existing orders retain an immutable requirements snapshot. No implicit recalculation of existing orders. |
| Which roles may authorize adjustments and cancel orders? | Propose inventory operators and administrators for reasoned adjustments, and production planners for cancellation of draft/reserved orders. Explicitly defer elevated approval, admin overrides and exact authorization semantics to issue #3. |
| What volume should the first release support? | Use a controlled, reproducible fictional dataset for development and demonstrations. Production sizing, throughput targets and latency SLOs are deferred until a measured baseline exists. Do not claim production capacity before benchmarking. |

## Risks and review gates

- **Business validity:** no customer interviews or field validation have been performed. Validate the personas and workflow with the project owner; avoid presenting assumptions as market research.
- **Physical reconciliation:** recording consumption only on completion and excluding post-start recovery leaves real manufacturing exceptions unmodeled.
- **Concurrent mutations:** the domain review must specify reservation, adjustment, cancellation, completion and duplicate-request behavior, then translate them into testable scenarios.
- **Authorization:** the proposed persona permissions are preliminary until the least-privilege matrix is agreed.

Before approving this brief:

- [ ] Confirm the target personas and that the receiving-to-completion workflow represents the intended demonstration.
- [ ] Confirm the single-warehouse, whole-unit, single-level BOM and full-completion scope.
- [ ] Confirm the proposed consumption timing and limitations for damaged material and started orders.
- [ ] Accept the explicitly deferred authorization, recovery and sizing decisions.

After scope approval, continue with [issue #2](https://github.com/DannyGuevara1/stockflow/issues/2) for detailed domain invariants, [issue #3](https://github.com/DannyGuevara1/stockflow/issues/3) for authorization, and [issue #4](https://github.com/DannyGuevara1/stockflow/issues/4) for architecture and technology selection.
