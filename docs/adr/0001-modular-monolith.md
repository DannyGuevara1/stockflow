# ADR 0001: Start with a modular monolith

- **Status:** Proposed
- **Date:** 2026-12-22

## Context

The MVP is an inventory and production application whose most important operations require atomic changes to several related records. It will initially be developed as a portfolio project with a limited release scope.

## Options

1. A layered monolith organized primarily by technical layer.
2. A monolith organized by business capability with explicit module interfaces.
3. Independently deployed microservices that communicate over the network.

## Proposed decision

Choose option 2. Keep the backend as a single deployable application, backed by PostgreSQL, with modules for identity, catalog, inventory, production and audit/reporting.

## Rationale

This approach allows business concerns to remain separated without introducing distributed failure handling, inter-service networking, or eventual consistency into a workflow that benefits from local database transactions. It also keeps deployment and debugging manageable for the first release.

## Consequences

- Positive: fewer moving parts; simpler atomic operations; module boundaries support focused tests and future refactoring.
- Negative: modules share runtime resources and deployment cadence; uncontrolled dependencies could erode boundaries.
- Mitigation: explicit public module interfaces, dependency reviews, and tests covering cross-module workflows.

## Revisit when

Measurements show distinct scaling or availability requirements, or established module boundaries need independent deployment. Until then, additional infrastructure needs evidence rather than preference.
