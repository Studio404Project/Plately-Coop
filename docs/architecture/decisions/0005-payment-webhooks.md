# ADR 0005: Payment Handling

- **Status:** Proposed
- **Date:** 2026-12-10
- **Decision owners:** Plately project team

## Context

The core Plately flow is: a business publishes available Surprise Boxes, a customer reserves a quantity in the app, and the customer visits the business to collect the reservation.

The reservation itself immediately claims the stock. It is not waiting for an online payment to complete, and no payment countdown or temporary stock hold is part of the core flow.

The payment method and timing have not yet been selected.

## Options to evaluate

1. Payment at the business during collection (for example, using the business's existing payment methods).
2. Online payment in the app before collection.
3. Support more than one payment method, if operationally and technically justified.

## Current direction

Do not make an external payment provider, checkout session, or webhook integration a prerequisite for implementing the reservation flow.

First decide how customers pay and how businesses receive funds. If online payments are later selected, evaluate provider capabilities and document the integration in a follow-up ADR.

Regardless of payment method:

- A client-side message must not be treated as proof of an online payment.
- If provider webhooks are used, signatures must be verified and events processed idempotently.
- Payment failures must not silently undo a valid reservation; any stock release must follow an explicit cancellation/fulfilment policy.

## Open decisions

- Is payment made at the business during pickup or in the app?
- Which payment methods are needed for the pilot?
- If online payment is introduced, which provider supports the pilot market and required payout model?
- How are refunds and business payouts handled?

## Consequences

- Reservation and stock allocation can be implemented independently of payment-provider selection.
- The MVP avoids premature integration work.
- Payment operations and commercial terms remain an explicit follow-up decision.
