# Plately — Initial REST API Design

> Status: Draft for technical discussion · Base path: `/api/v1`  
> Related: [MVP Scope](../MVP-SCOPE.md) · [Use Cases](USE-CASES.md) · [ER Diagram](ER-DIAGRAM.md)

## 1. Purpose
The API supports offer discovery/management, personal QR identity, staff-confirmed purchase attribution, internal points accounting, analytics, and business subscriptions/promotions.

It does not create reservations, orders, checkout sessions, food-sale payments, or pickup tokens. Customers buy from the business and pay it directly.

## 2. Authentication and access

| Actor | Access |
|---|---|
| Anonymous visitor | Browse public offers/business details if enabled. |
| Customer | Own profile, personal QR, purchase activity, points. |
| Business member | Authorized business profile/offers, QR scans, purchase confirmation, analytics. |
| Administrator | Moderation, audit, support, plan administration. |

Permissions derive from authenticated identity and stored memberships, never from a client-supplied role.

## 3. Endpoint outline

### Account
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/auth/register` | Register |
| POST | `/auth/login` | Authenticate |
| GET/PATCH | `/users/me` | Read/update profile |
| GET | `/users/me/qr` | Retrieve/rotate personal QR credential |
| GET | `/users/me/purchase-events` | Own purchase activity |
| GET | `/users/me/points` | Points balance when exposed |
| GET | `/users/me/points/ledger` | Points history when exposed |

### Discovery
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/offers` | Browse published Surprise Box offers |
| GET | `/offers/{offer_id}` | Offer details |
| GET | `/businesses/{business_id}` | Public business profile |

Nearby filtering may use latitude, longitude, radius, availability window, price range, and pagination. Quantity is indicative, never guaranteed live inventory.

### Business and offers
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/businesses` | Submit business profile |
| GET | `/businesses/mine` | Managed businesses |
| PATCH | `/businesses/{business_id}` | Update profile |
| POST | `/businesses/{business_id}/offers` | Create offer |
| GET | `/businesses/{business_id}/offers` | List offers |
| PATCH | `/businesses/{business_id}/offers/{offer_id}` | Edit offer |
| POST | `/businesses/{business_id}/offers/{offer_id}/publish` | Publish |
| POST | `/businesses/{business_id}/offers/{offer_id}/pause` | Pause |
| POST | `/businesses/{business_id}/offers/{offer_id}/sold-out` | Mark sold out |
| POST | `/businesses/{business_id}/offers/{offer_id}/complete` | Close offer |

Offer fields include title, general description, contents/allergen information, price per box, currency, indicative quantity, availability window, and status. An offer is a batch of Surprise Boxes, not a menu of selectable dishes.

### QR and purchase attribution
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/businesses/{business_id}/purchase-events/scan` | Validate customer QR |
| POST | `/businesses/{business_id}/purchase-events` | Staff confirms on-site purchase and quantity |
| GET | `/businesses/{business_id}/purchase-events` | Business event history |
| GET | `/purchase-events/{event_id}` | Own/authorized event details |

Illustrative request:
```json
{
  "qr_token": "opaque-short-lived-token",
  "offer_id": "uuid-or-null",
  "reported_box_quantity": 2,
  "idempotency_key": "unique-value"
}
```

QR identifies the Plately user; it is not a payment instrument or proof of payment. An authorized staff member must explicitly confirm that an on-site sale occurred. Record user, business, staff member, timestamp, optional offer, and reported quantity. This is a staff-confirmed attribution event, not POS-verified accounting. Protect against replay and duplicate submissions.

### Points
Points accrual is an internal server-side operation linked idempotently to eligible purchase events. No client endpoint may award or modify points. During MVP, points are non-redeemable and may remain hidden in the UI.

### Analytics and business subscriptions
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/businesses/{business_id}/analytics` | Views, interactions, confirmed events and reported quantities |
| GET | `/businesses/{business_id}/subscription` | View plan/status |
| POST | `/businesses/{business_id}/subscription` | Start/change plan after billing design |
| GET | `/promotion-products` | Available promotion formats |
| POST | `/businesses/{business_id}/promotions` | Create paid promotion when enabled |

Subscription and promotion billing are business-to-platform payments, separate from customer purchases of food. Endpoints are placeholders until pricing, provider, invoice, and plan rules are selected.

## 4. Cross-cutting requirements
- Enforce ownership and business membership on protected resources.
- Use short-lived/rotating QR credentials; never encode internal IDs or personal data.
- Idempotency and replay protection for purchase confirmation.
- Audit who confirmed what, when, and for which business.
- Server-side points accrual with unique event linkage.
- Clearly distinguish staff-reported attribution from POS-verified sales.
- Apply data minimization, pagination, rate limits, and structured observability.

## 5. Decisions required
1. Authentication and account verification.
2. Whether browsing requires an account.
3. QR lifetime, rotation, and scan/confirm UX.
4. Whether events must reference a specific offer.
5. Quantity reporting and correction policy.
6. Subscription tiers, prices, billing provider, and invoices.
7. Paid promotion formats/pricing.
8. Points accrual and correction policy.
9. Privacy, retention, and anti-abuse requirements.

## 6. Implementation sequence
1. Authentication and schemas.
2. Business profiles and offer CRUD.
3. Public discovery.
4. Personal QR and staff scanning.
5. Purchase-event confirmation and audit.
6. Internal points ledger with redemption disabled.
7. Basic analytics.
8. Subscription/promotion billing after commercial decisions.

Keep the API focused on discovery and on-site purchase attribution, not online checkout or inventory management.
