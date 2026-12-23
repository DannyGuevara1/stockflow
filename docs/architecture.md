# Architecture overview

**Status:** Proposed

## Context and design goals

StockFlow is a web application with a relational transactional core. The dominant design goals are domain correctness, understandable module boundaries, testability and reproducible deployment. The first release does not require independent service scaling.

```mermaid
flowchart TD
    U[Web users] --> W[Web client]
    W -->|HTTPS / REST| B
    subgraph B[Modular backend]
        I[Identity and access]
        C[Catalog and BOM]
        S[Inventory]
        P[Production]
        A[Audit and reporting]
        P --> C
        P --> S
        S --> A
        P --> A
    end
    B --> D[(PostgreSQL)]
```

## Proposed module responsibilities

| Module | Owns |
| --- | --- |
| Identity | Authentication and authorization |
| Catalog | Items and bill-of-material definitions |
| Inventory | Stock balances, reservations and movements |
| Production | Work order lifecycle and orchestration of inventory operations |
| Audit and reporting | Read models, traceability, and operational summaries |

The production workflow coordinates catalog and inventory via explicit module interfaces. Database transactions span related operations when atomicity is required; module boundaries are not intended to create distributed transactions.

## Technology candidates

| Concern | Candidate | Rationale |
| --- | --- | --- |
| API | Node.js, TypeScript, NestJS | Typed contracts, module organization and dependency injection |
| Persistence | PostgreSQL | Relational constraints and transactional semantics |
| Data access | Prisma with direct SQL where justified | Typed access plus flexibility for locking/atomic updates |
| UI | React, TypeScript, Vite | Interactive operational workflows |
| Styling | Tailwind CSS and accessible components | Consistent interfaces |
| Testing | Jest, Playwright | Unit, integration and browser-level tests |
| Tooling | Docker Compose, GitHub Actions | Repeatable development and CI |

These are candidates, not claims of implementation. Versions and alternatives will be assessed before scaffolding.

## Consistency strategy

A reservation is not a read-then-write check performed outside a transaction. The implementation must ensure that concurrent reservations cannot over-allocate stock. Candidate strategies include deterministic row locking or conditional updates guarded by available quantity. All writes for one order must commit or roll back together. Database constraints act as an additional safety net.

The implementation ADR will compare isolation, contention, deadlocks, retry policy and test evidence before selecting a strategy.

## API and errors

- Document the public HTTP contract with OpenAPI.
- Use consistent HTTP status codes and structured problem responses based on RFC 9457.
- Validate incoming payloads at the API boundary, but enforce domain invariants independently.
- Protect mutations with authorization and scoped idempotency where applicable.

## Test strategy

- Unit tests: BOM demand calculation, state transitions, pure business rules.
- Integration tests: database constraints, transaction rollback, authorization, idempotency, concurrent reservations with real separate database connections.
- End-to-end tests: receive materials, create order, reserve, start, complete, and review history.
- Performance checks: document dataset, environment, and measurements before making performance claims.

## Deployment direction

A web client and API backed by PostgreSQL. Local development uses a reproducible containerized stack. CI should verify changes on every pull request. Hosting, backups, observability details and secrets management will be recorded before deployment.
