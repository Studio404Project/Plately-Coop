# ADR 0006: Business Subscription and Promotion Model

- **Status:** Accepted
- **Date:** 2026-12-10

## Context
Plately brings nearby customers to food businesses through discounted Surprise Box offers. Customers buy and pay the business directly. Plately cannot observe every sale unless the business has a POS integration, so a commission based on self-reported sales would be difficult to verify.

## Decision
The initial commercial direction is:
- Monthly subscription paid by the business for platform presence and tools.
- Optional paid promotion for featured offers/businesses and campaigns.
- No per-box commission in the initial model.
- No fee charged to customers for discovery or QR attribution.
- Food-sale payments remain between customer and business.

Subscription tiers, prices, trial period, promotion formats/prices, billing provider, and invoices remain open for validation.

## Consequences
- Revenue is not dependent on complete sales reporting.
- QR-confirmed purchase data can demonstrate value without being the billing basis.
- Subscription and promotion billing is separate from food purchases.
- Plately must validate willingness to pay and retention with pilot businesses.

## Revisit when
Revisit commission only if POS integrations or another trustworthy, low-friction source provides sufficiently complete sales data and the economics justify it.
