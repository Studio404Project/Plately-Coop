# Plately — Architecture Decision Records

Architecture Decision Records (ADRs) capture important technical decisions, their context, alternatives, and consequences.

These records support the MVP design; they do not imply that the proposed choices have been approved or implemented.

## Status definitions

- **Proposed** — recommendation for team review; not yet approved.
- **Accepted** — explicitly agreed and selected.
- **Superseded** — replaced by a later decision.
- **Deprecated** — no longer recommended.

## Decision log

| ADR | Topic | Current status | Summary |
|---|---|---|---|
| [0001](0001-modular-monolith.md) | Application architecture | Proposed | Start with a modular monolith rather than microservices. |
| [0002](0002-database-and-persistence.md) | Database and persistence | Proposed | PostgreSQL with SQLAlchemy and Alembic. |
| [0003](0003-reservation-stock-allocation.md) | Reservation and stock allocation | Proposed | Temporarily hold stock when a reservation is created; release it on expiry or failure. |
| [0004](0004-reservation-vs-order.md) | Reservation vs. order terminology | Proposed | Keep `Reservation` as the initial backend aggregate; use customer-facing wording consistently. |
| [0005](0005-payment-webhooks.md) | Payment confirmation | Proposed | Treat verified provider events as authoritative and process them idempotently. |

## How to add an ADR

1. Give the decision a sequential number.
2. Describe the context and constraints.
3. List realistic options, including the status quo.
4. State the recommendation and its consequences.
5. Keep unresolved product or commercial policy separate from technical implementation.
6. Do not mark an ADR Accepted until the team explicitly agrees.

An accepted ADR should remain in the history if it is later superseded; update its status and link the replacing decision.
