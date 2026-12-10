# ADR 0003: Reservation and Surprise Box Stock Allocation

- **Status:** Proposed
- **Date:** 2026-12-10
- **Decision owners:** Plately project team

## Context

An offer represents a quantity of Surprise Boxes available for a defined pickup window. Customers reserve a quantity of boxes; they do not select individual dishes.

The platform must prevent overselling when multiple customers try to reserve the last available boxes. At the same time, unpaid checkout sessions must not lock stock indefinitely.

The exact commercial policy (hold duration, cancellation rights, late pickup, and no-show handling) remains a product decision and requires validation.

## Options considered

1. **Hold stock when a reservation is created**, then release it if payment is not completed before a deadline.
2. Hold stock only when payment initiation begins.
3. Decrement stock only after confirmed payment.

## Recommendation

Use a **temporary stock hold at reservation creation** as the initial technical proposal:

1. In one database transaction, validate that the offer is purchasable and has enough available boxes.
2. Atomically allocate the requested quantity and create a `pending_payment` reservation.
3. Give the reservation a configurable payment deadline.
4. On verified successful payment, transition the reservation to `paid`; the allocated stock remains consumed.
5. On payment failure, cancellation, or expiry, release the allocation exactly once, subject to the final cancellation policy.
6. Ensure a late payment event cannot silently revive an expired reservation or create a paid order without available fulfilment capacity. Such cases require an explicit exception/refund workflow.

Use a row lock or conditional atomic update so concurrent requests cannot allocate the same stock.

## Product decisions still required

This ADR does **not** set the payment deadline or final customer policy. The team must decide:

- How long an unpaid reservation may hold stock.
- Whether the hold starts immediately on reservation creation or at a defined checkout step.
- Whether customers can cancel after payment and under what conditions.
- What happens when payment confirmation arrives after expiry.
- What happens for late pickup, no-show, or business-side fulfilment failure.

## Consequences

### Positive

- Customers receive a short, predictable opportunity to complete checkout.
- Stock cannot be sold twice through concurrent reservations.
- The policy is implementable with a database transaction and scheduled expiry processing.

### Negative

- Abandoned checkouts temporarily hide stock from other customers.
- Expiry processing and late payment handling add complexity.
- The hold duration affects conversion and stock availability and must be validated in the pilot.

## Revisit when

Use pilot data on checkout completion time, abandoned reservations, and demand for the last available boxes to tune or replace the policy.
