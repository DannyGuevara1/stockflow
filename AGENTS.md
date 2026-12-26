# StockFlow agent guidelines

## Purpose and current status

StockFlow is a portfolio project for reliable inventory and production management across small manufacturing businesses. Example data is fictional; the domain must not be coupled to keyboard manufacturing.

The project is in M0 (discovery and domain design). The application and its tooling have not yet been implemented. Consult the current roadmap, issues, and accepted decisions before starting work; proposed requirements, architecture, and technology choices are not automatically approved.

## Sources of truth

Read the relevant documents before proposing or changing behavior:

- [Product brief](docs/product-brief.md): problem, users, MVP scope, and assumptions.
- [Requirements](docs/requirements.md): functional requirements and acceptance criteria.
- [Domain model](docs/domain-model.md): entities, lifecycle, and inventory rules.
- [Architecture](docs/architecture.md) and [ADRs](docs/adr/): design constraints, trade-offs, and decision status.
- [Roadmap](docs/roadmap.md): sequencing, dependencies, and definition of done.

If documents conflict or a business rule is unresolved, identify the conflict and ask the project owner to decide before implementing the affected behavior. Do not silently treat an open proposal or draft pull request as an accepted decision.

## Working agreement

1. Identify the relevant issue, intended outcome, acceptance criteria, and affected modules or documents. Inspect the current branch, working tree, and existing implementation before editing.
2. For a nontrivial task, propose a concise plan with assumptions, alternatives, trade-offs, and a verification strategy. Ask for approval before changing product scope, selecting foundational technologies, changing architectural boundaries, or altering consequential business rules.
3. Implement the smallest coherent change that satisfies the agreed criteria. Avoid unrelated refactors, speculative abstractions, and new dependencies without a concrete need.
4. Work on a focused branch associated with an issue; preserve existing user changes. Do not commit or push directly to the default branch, force-push, merge pull requests, or close issues without explicit owner authorization.
5. Inspect the diff, run relevant checks, and report results, limitations, and remaining risks. Do not claim success based on unexecuted tests.
6. When asked to publish changes, create or update a focused pull request that explains the problem, chosen solution, verification evidence, and any decisions still awaiting approval. Link the relevant issue.

## Engineering standards

- Keep business rules independent of HTTP request validation and UI behavior. Follow accepted module boundaries and avoid introducing a second architectural style without a clear reason.
- Protect inventory correctness: no negative stock or reservations, no over-allocation, atomic related changes, valid order transitions, traceable mutations, and safe handling of repeat requests. Consult the approved requirements for exact semantics; do not infer answers to unresolved cases.
- Prefer database-backed guarantees and transaction-aware tests where correctness depends on persistence or concurrent operations. Do not assume a single-threaded JavaScript runtime prevents concurrent requests or database races.
- Validate inputs at the system boundary and enforce authorization server-side with least privilege. Never trust client-side checks alone.
- Preserve useful error context without leaking sensitive data. Follow the accepted API error contract when it is established.
- Never commit credentials, tokens, private company information, real customer data, or local secrets. Use fictional fixtures and documented environment-variable examples without live values.
- Verify dependency necessity and compatibility before adding or upgrading packages. Record substantial architectural decisions in an ADR, including context, alternatives, rationale, and consequences.

## Verification

Choose checks that demonstrate the acceptance criteria, including relevant success, failure, boundary, and authorization cases. For stock operations, consider concurrent requests, rollback, repeated mutations, and invalid lifecycle transitions.

- For documentation-only changes, check consistency with linked documents, paths, and proposed versus accepted decisions.
- Once code and test tooling exist, run the project's documented commands for applicable lint, type checks, builds, unit tests, integration tests, and end-to-end tests. Derive actual commands from repository files; do not invent them.
- Use real database integration tests for transaction and concurrency behavior once such infrastructure exists.
- Report which commands were run and their outcomes. If the environment prevents a check, say what was not verified and why. Never suppress failures or weaken assertions to obtain passing tests.

## Communication and mentoring

- Use English for repository documentation, identifiers, commit messages, and pull requests; explain the work to the project owner in Spanish unless requested otherwise.
- Explain why a significant change is needed, what alternatives were considered, and how to verify it. Clarify what is observed, assumed, or proposed.
- Invite the owner to reason through consequential trade-offs before providing a final recommendation. Do not block safe, incremental work on inconsequential implementation details.
- Present focused review questions or small exercises when useful; the goal is independent engineering judgment, not dependence on the agent.

These guidelines complement review and automated controls; they do not replace them.
