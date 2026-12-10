# ADR 0005: Customer Payment Handling

- **Status:** Superseded
- **Date:** 2026-12-10

## Context
An earlier concept considered collecting customer payments in Plately or selecting an online payment provider. That is not the current product model.

## Superseding decision
Customers pay the food business directly at the business using its existing payment methods. Plately does not collect or redistribute the price of Surprise Boxes and does not require food-sale checkout, payment webhooks, refunds, or payouts.

Plately may later process **business subscription and paid-promotion fees**. That is a separate business-to-platform billing flow and requires its own provider and commercial decision.

See [Business Model](../../business-model.md) and [ADR 0006](0006-business-subscription-and-promotion.md).
