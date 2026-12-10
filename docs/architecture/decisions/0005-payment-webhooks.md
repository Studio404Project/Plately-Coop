# ADR 0005: Payment Confirmation and Webhook Processing

- **Status:** Proposed
- **Date:** 2026-12-10
- **Decision owners:** Plately project team

## Context

A customer may be redirected back from an external checkout page before the backend has received authoritative payment confirmation. Providers may retry webhook delivery, deliver events more than once, or deliver events out of order.

The platform must not mark an unpaid reservation as paid based only on client-side state, and must not process the same provider event twice.

## Options considered

1. Treat the client redirect or frontend callback as payment success.
2. Treat verified provider webhooks as authoritative and process them idempotently.
3. Poll the provider API as the only confirmation mechanism.

## Recommendation

Use **verified provider events as the normal payment-confirmation mechanism**, with an explicit provider API verification/reconciliation path where necessary.

- Verify webhook signatures and any provider-specific authenticity requirements.
- Persist provider event identifiers and enforce deduplication.
- Make payment state transitions idempotent and safe under retries.
- Update payment and reservation state within a database transaction.
- Handle out-of-order and late events explicitly.
- Never expose provider secrets or trust a client-supplied "paid" flag.
- Keep provider-specific code behind a payment adapter so the provider can be selected independently of the reservation domain.

The selected payment provider, supported methods, refund operations, and business payout model remain undecided.

## Consequences

### Positive

- Payment status is based on a trusted source rather than browser behaviour.
- Duplicate deliveries do not create duplicate state transitions.
- Provider-specific details remain isolated from core reservation logic.

### Negative

- Webhook verification, retries, event persistence, and reconciliation add implementation work.
- Payment and reservation states need a clearly defined transition policy.
- Provider outages or delayed events require customer-visible pending states and operational handling.

## Revisit when

Finalize provider-specific details after selecting a payment provider suitable for the pilot market and confirming its webhook, refund, and payout capabilities.
