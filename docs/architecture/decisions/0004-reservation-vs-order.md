# ADR 0004: Reservation vs. Order as the Core Transaction

- **Status:** Proposed
- **Date:** 2026-12-10
- **Decision owners:** Plately project team

## Context

Current MVP documentation uses both customer-facing language such as "order" and the backend/API term `Reservation`. The ER model currently treats `Reservation` as the record connecting a customer, one Surprise Box offer, quantity, price snapshot, payment, and fulfilment lifecycle.

Introducing separate Reservation and Order entities too early could duplicate state and make the initial flow harder to reason about.

## Options considered

1. **One aggregate named `Reservation`:** it represents the customer's commitment to purchase a quantity and progresses through payment and fulfilment.
2. **Separate `Reservation` and `Order` entities:** reservation temporarily holds stock; a distinct order is created after payment.
3. **One aggregate named `Order`:** use order terminology throughout the backend and API.

## Recommendation

For the initial MVP, keep one backend aggregate named **`Reservation`**:

- It records the customer, offer, quantity, price/currency snapshot, and lifecycle state.
- It can progress through pending payment, paid, collected, expired, or cancelled states as the final state machine defines.
- Payment attempts remain separate records because payment processing has its own lifecycle.
- Pickup credentials remain separate records because they have their own security and consumption rules.

Customer-facing screens may use the familiar word **Order** where it improves clarity, but API and database terminology should remain consistent. Avoid creating a second `Order` table that duplicates the same transaction.

## Consequences

### Positive

- One source of truth for the purchase lifecycle.
- Simpler initial schema and API.
- Payment attempts and pickup credentials remain independently modelled.

### Negative

- The word "reservation" may sound like a temporary hold rather than a paid purchase.
- If the product later needs carts, multi-offer checkout, split fulfilment, or a distinct post-payment order lifecycle, the model may need to evolve.

## Revisit when

Reconsider if research or implementation reveals genuinely distinct reservation and order lifecycles, rather than merely different names for the same transaction.
