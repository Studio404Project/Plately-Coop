# ADR 0004: Reservation as the Core Transaction

- **Status:** Accepted
- **Date:** 2026-12-10
- **Decision owners:** Plately project team

## Context

Plately is a surplus-food reservation platform. A customer chooses an available Surprise Box offer and quantity in the app, then visits the business to collect the reservation.

This is not a conventional online shop flow that creates a temporary cart, completes checkout, and then converts a reservation into an order. The reservation itself is the central transaction.

## Decision

Use one backend aggregate named **`Reservation`**. Do not introduce a separate `Order` entity for the MVP.

A reservation records:

- The customer who made it.
- The Surprise Box offer.
- The quantity reserved.
- A snapshot of the relevant offer price and currency, where applicable.
- Its lifecycle status and timestamps.
- Collection confirmation and any relevant fulfilment outcome.

The reservation immediately claims the selected stock when created. Payment is not a prerequisite for stock allocation in the core flow; the payment method and timing remain a separate product decision.

Use `Reservation` consistently in the backend, database, and API. Customer-facing interface wording may say "бронювання" / "reservation"; do not create an additional order record merely to use the word "order".

Pickup verification data may remain a separate entity or credential if needed for secure collection.

## Consequences

### Positive

- One clear source of truth for the customer's claim on surplus stock.
- No duplicated reservation/order lifecycle.
- The data model matches the actual customer journey.

### Negative

- The reservation lifecycle must account for cancellation, no-show, business-side cancellation, and collection.
- Payment details may need to be attached later if the chosen payment method requires recording them.

## Revisit when

Reconsider only if the product later introduces genuinely separate concepts, such as multi-business checkout, carts containing multiple offers, or a distinct fulfilment order lifecycle.
