# ADR 0004: Reservation as the Core Transaction

- **Status:** Superseded
- **Date:** 2026-12-10

## Context
An earlier design selected Reservation as the core transaction and rejected a separate Order entity. The product direction has since changed.

## Superseding decision
The current MVP has neither Reservation nor Order. Plately does not accept orders or payments for food. A customer discovers an offer, visits the business, buys directly, and may present a personal QR so staff can confirm an attributed purchase.

The relevant record is a **PurchaseEvent**, which is an analytics/attribution event, not an order, reservation, proof of payment, or fulfilment contract.

See [MVP Scope](../../MVP-SCOPE.md), [ER Diagram](../../diagrams/ER-DIAGRAM.md), and [ADR 0007](0007-qr-attribution-and-deferred-points.md).
