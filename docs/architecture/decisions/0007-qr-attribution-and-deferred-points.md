# ADR 0007: QR Purchase Attribution and Deferred Points

- **Status:** Accepted
- **Date:** 2026-12-10

## Context
Plately needs a practical way to measure whether its offers bring customers into partner businesses. The platform does not process food payments and cannot independently observe every on-site sale. A QR interaction can connect a Plately user with a staff-confirmed purchase.

A future loyalty programme could reward customers, but Plately should not create a financial liability before it has revenue and partner funding.

## Decision

### QR purchase attribution
- Each customer has a personal Plately QR credential.
- At the point of sale, the customer may present the QR.
- An authorized staff member scans it and explicitly confirms that an on-site purchase occurred, including the reported number of boxes.
- Plately records the customer, business, confirming staff member, timestamp, and reported quantity.
- The event is a staff-confirmed attribution record, not independently verified POS evidence or a payment instrument.
- Duplicate submissions and replay must be prevented.
- The workflow should be optional and fast; it must not block a normal sale.

### Deferred points
- Eligible confirmed purchase events may accrue internal Plately Points from the beginning.
- Points may remain hidden in the customer interface until a Rewards programme is launched.
- Points are not money, have no guaranteed cash value, and are not redeemable in the MVP.
- Keep an auditable ledger and prevent duplicate accrual.
- Launch redemption only when funding, partner participation, programme rules, and user communication are ready.
- Do not promise future monetary value or redemption before those terms exist.

## Consequences
- Plately can measure staff-confirmed attributed purchases without taking payment.
- The data is useful but incomplete and should not be treated as total sales accounting.
- Hidden accrual can support a future launch, but creates an obligation to maintain accurate, secure, explainable records.
- Rewards must be funded before redemption is offered.

## Revisit when
Review the attribution flow after pilot use and review Rewards only when a funded partner or platform budget exists.
