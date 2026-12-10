# Plately — Architecture Decision Records

ADRs capture important decisions, context, alternatives, and consequences.

## Status definitions
- **Proposed** — recommendation for review.
- **Accepted** — explicitly agreed and selected.
- **Superseded** — replaced by a later decision.
- **Deprecated** — no longer recommended.

## Decision log

| ADR | Topic | Status | Summary |
|---|---|---|---|
| [0001](0001-modular-monolith.md) | Application architecture | Proposed | Start with a modular monolith. |
| [0002](0002-database-and-persistence.md) | Database and persistence | Proposed | PostgreSQL, SQLAlchemy, Alembic. |
| [0003](0003-reservation-stock-allocation.md) | Reservation and stock allocation | Superseded | Previous reservation model; Plately no longer reserves or allocates stock. |
| [0004](0004-reservation-vs-order.md) | Reservation as core transaction | Superseded | Previous reservation model; no Reservation or Order transaction in current MVP. |
| [0005](0005-payment-webhooks.md) | Customer payment handling | Superseded | Customers pay businesses directly; Plately does not process food purchases. |
| [0006](0006-business-subscription-and-promotion.md) | Business monetization | Accepted | Subscription-first revenue plus optional paid promotion; no per-box commission initially. |
| [0007](0007-qr-attribution-and-deferred-points.md) | QR attribution and deferred loyalty | Accepted | Staff-confirmed QR purchase events feed analytics and hidden internal points; redemption is deferred. |

## How to add an ADR
1. Assign the next sequential number.
2. Describe context and constraints.
3. List realistic options.
4. State the decision and consequences.
5. Keep unresolved policy separate.
6. Mark Accepted only after explicit agreement.
