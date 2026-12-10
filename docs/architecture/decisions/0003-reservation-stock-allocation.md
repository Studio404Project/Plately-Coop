# ADR 0003: Reservation and Surprise Box Stock Allocation

- **Status:** Accepted
- **Date:** 2026-12-10
- **Decision owners:** Plately project team

## Context

Plately offers edible surplus in limited quantities. A business publishes the number of available Surprise Boxes, and a customer reserves a quantity through the app before visiting the business to collect them.

A reservation is the actual claim on the selected boxes, not a temporary checkout hold. The product is not designed around a shopping cart or a timed payment window. Customers are expected to act quickly while stock is available.

## Decision

When a reservation is successfully created, its quantity is immediately deducted from the offer's available quantity and becomes unavailable to other customers.

- There is **no temporary stock hold** before reservation.
- There is **no payment countdown or automatic reservation expiry**.
- There is **no automatic release of reserved boxes simply because time passed**.
- The reservation remains active until it is collected or explicitly cancelled/otherwise resolved under a policy defined by the product.
- The reservation operation must be atomic. Concurrent requests must not reserve more boxes than are available.
- If the requested quantity is no longer available, the reservation is rejected and the customer is shown the current availability.

The database can implement this with a conditional atomic update or a transaction with row-level locking. The implementation must guarantee that two customers cannot claim the same remaining box.

## Product rules still to define

The technical decision above does not settle every operational exception:

- Can a customer cancel a reservation, and until what point?
- What happens if a customer never arrives?
- Can a business cancel a reservation if it cannot provide the box?
- Can reserved boxes be manually returned to availability by an authorized business member or administrator?
- How is payment handled at collection, if applicable?

These are explicit cancellation and fulfilment policies, not automatic timeout behaviour.

## Consequences

### Positive

- The behaviour is simple and matches the surplus-reservation concept.
- Customers do not need to race against a checkout timer after claiming stock.
- The same stock-allocation rule applies regardless of the eventual payment method.

### Negative

- No-shows can leave boxes unavailable even when the customer does not collect them.
- Cancellation and operational recovery need clear rules and appropriate business/admin controls.
- Stock allocation must still be concurrency-safe.

## Revisit when

Revisit only if pilot evidence shows that no-shows or abandoned reservations materially harm availability and a different explicit product policy is needed.
