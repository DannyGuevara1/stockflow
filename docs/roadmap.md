# Delivery roadmap

**Status:** Discovery

Milestones describe intended outcomes and exit criteria, not calendar commitments.

## M0 — Discovery and domain design

- [ ] Review product scope and validate discovery questions.
- [ ] Finalize MVP roles and permission matrix.
- [ ] Confirm stock, BOM and work order policies.
- [ ] Review proposed requirements, examples and acceptance scenarios.
- [ ] Accept or revise the initial architecture decision.

**Exit:** Core rules are agreed, scope is bounded, and the first workflow has testable acceptance criteria.

## M1 — Project foundations

- [ ] Select and document technology stack.
- [ ] Establish repository structure, local environment and database migrations.
- [ ] Configure linting, type checking, test commands and CI.
- [ ] Scaffold API and web client with a health endpoint.

**Exit:** A fresh clone builds and tests using documented commands.

## M2 — Catalog and stock

- [ ] Implement identity and role-based authorization.
- [ ] Implement catalog and BOM management.
- [ ] Implement stock receipts, adjustments and movement history.
- [ ] Implement inventory views and forms in the web client.

**Exit:** Authorized users can maintain fictional materials and reconcile stock movements.

## M3 — Production workflow

- [ ] Implement work order lifecycle and material snapshot.
- [ ] Implement atomic reservation, cancellation and completion.
- [ ] Add idempotency and conflict reporting.
- [ ] Verify concurrency and rollback against PostgreSQL.
- [ ] Build work order UI and shortage feedback.

**Exit:** End-to-end order execution works; overselling and duplicate mutations are prevented under tested scenarios.

## M4 — Release readiness

- [ ] Build dashboard and audit views.
- [ ] Review access control, validation and operational logging.
- [ ] Run E2E tests and document performance measurements.
- [ ] Deploy a demo containing fictional data.
- [ ] Write setup instructions, a demo walkthrough and an engineering case study.

**Exit:** A reviewer can inspect the design, try the demo, reproduce the tests and understand trade-offs.

## Definition of done

- Acceptance criteria demonstrated with tests or reproducible evidence.
- Domain rules, authorization and error cases considered.
- Changes reviewed in a focused pull request.
- Build, lint and applicable automated tests pass.
- Documentation and decisions updated when behavior or design changes.
- No credentials, private company information or real customer data committed.

## Working agreement

Use GitHub Issues for individual tasks and pull requests for reviewable increments. Keep work small and vertical when possible. Update milestones when scope or dependencies change; record major technical decisions in ADRs.
