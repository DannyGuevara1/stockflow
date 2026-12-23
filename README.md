# StockFlow

Inventory and production management for small manufacturing businesses.

StockFlow is a full-stack engineering project focused on reliable inventory operations, material reservations, and manufacturing work orders. Its purpose is to make stock availability and production readiness visible without relying on disconnected spreadsheets.

**Status:** Discovery and architecture planning. The application has not been implemented yet.

## Planned capabilities

- Maintain a catalog of raw materials and finished products.
- Track receipts, adjustments, stock balances, and reservations.
- Define bills of materials (BOMs) for manufactured products.
- Plan, reserve, start, complete, and cancel production orders.
- Prevent over-allocation when concurrent requests compete for the same stock.
- Enforce role-based access and retain an auditable history of inventory changes.
- Provide a web dashboard for inventory and production operations.

## Engineering focus

The project prioritizes correct business behavior, explicit domain invariants, transactional consistency, concurrency testing, and a maintainable architecture. The initial proposal is a modular monolith with a relational database and a separate web client.

## Documentation

| Document | Purpose |
| --- | --- |
| [Product brief](docs/product-brief.md) | Problem, users, scope, assumptions, and success criteria |
| [Requirements](docs/requirements.md) | Functional and quality requirements with acceptance criteria |
| [Domain model](docs/domain-model.md) | Core entities, relationships, states, and inventory invariants |
| [Architecture](docs/architecture.md) | Proposed components, module boundaries, and quality strategy |
| [ADR 0001](docs/adr/0001-modular-monolith.md) | Rationale and trade-offs for the proposed architecture |
| [Roadmap](docs/roadmap.md) | Delivery milestones and definition of done |

## Current direction

The next milestone is to validate the domain rules and scope before scaffolding the application. Technology choices are provisional and will be recorded in architecture decisions as they are evaluated.

This project uses fictional manufacturing data for development and demonstration.
