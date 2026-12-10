# Plately — Initial REST API Design

> **Status:** Draft for technical discussion  
> **Scope:** Initial MVP  
> **Base path:** `/api/v1`  
> **Related documents:** [MVP Scope](../MVP-SCOPE.md) · [MVP Use Cases](USE-CASES.md) · [ER Diagram](ER-DIAGRAM.md)

## 1. Purpose and conventions

This document proposes the first HTTP API boundary for the Plately MVP. It is an API contract draft, not an implementation specification. Request and response fields may change after the payment provider, authentication method, and reservation rules are selected.

The API supports one core transaction: a business publishes a Surprise Box offer, a customer reserves one or more boxes, pays, and collects the order using a pickup token.

### Conventions

- JSON request and response bodies unless otherwise stated.
- UUID identifiers for resources.
- Timestamps use ISO 8601 with timezone information; store and compare timestamps consistently in UTC.
- Money is represented as decimal strings and accompanied by an ISO currency code. Do not use binary floating-point for monetary calculations.
- All protected endpoints require authentication. Business endpoints additionally require membership and permission for the relevant business.
- List endpoints should support pagination, with a consistent response envelope.
- Mutating requests that may be retried by clients should support an idempotency key, especially reservation creation and payment initiation.
- The server is authoritative for prices, totals, permissions, availability, and state transitions.

## 2. Authentication and authorization

Authentication provider and token format are not selected yet. The draft assumes bearer-token authentication:

`Authorization: Bearer <access_token>`

| Role / relationship | Access |
|---|---|
| Anonymous visitor | Browse published offers and view public business/offer details, if public browsing is enabled. |
| Customer | Manage own profile, reservations, payments, pickup token, and eligible reviews. |
| Business member | Manage only businesses to which the user has an active membership, subject to membership permissions. |
| Administrator | Access moderation and support endpoints. |

A user's role must never be trusted merely because it appears in a request body. The backend derives permissions from the authenticated identity and stored membership/administration records.

## 3. Resource and endpoint overview

### Authentication and account

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/auth/register` | Create a customer account | Public |
| POST | `/auth/login` | Authenticate and issue tokens | Public |
| POST | `/auth/refresh` | Refresh an access token | Authenticated refresh session |
| POST | `/auth/logout` | Revoke the current refresh session | Authenticated |
| GET | `/users/me` | Get current user's profile | Authenticated |
| PATCH | `/users/me` | Update allowed profile fields | Authenticated |

Account verification, password reset, and social login requirements remain to be selected.

### Public discovery

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/offers` | Browse published Surprise Box offers | Public or authenticated |
| GET | `/offers/{offer_id}` | View offer details | Public or authenticated |
| GET | `/businesses/{business_id}` | View public business profile | Public or authenticated |

Suggested `GET /offers` query parameters:

- `latitude`, `longitude`, and `radius_km` for nearby discovery.
- `pickup_from` and `pickup_to` for pickup-window filtering.
- `min_price`, `max_price`, and `currency`.
- `page` and `page_size`.

Location filtering and sorting should be implemented server-side. The API should not return unpublished, paused, expired, or sold-out offers as currently purchasable.

### Business management

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/businesses` | Submit a business profile | Authenticated |
| GET | `/businesses/mine` | List businesses available to the current user | Business member |
| GET | `/businesses/{business_id}/manage` | View managed business details | Authorized member |
| PATCH | `/businesses/{business_id}` | Update business profile | Authorized member |
| GET | `/businesses/{business_id}/members` | List business members | Owner/admin permission |
| POST | `/businesses/{business_id}/members` | Invite or add a member | Owner/admin permission |

The exact onboarding and invitation flow can be simplified for a small pilot. A business should not be allowed to publish offers until its account has the required approval status.

### Surprise Box offer management

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/businesses/{business_id}/offers` | Create a draft Surprise Box offer | Authorized member |
| GET | `/businesses/{business_id}/offers` | List a business's offers | Authorized member |
| GET | `/businesses/{business_id}/offers/{offer_id}` | View a managed offer | Authorized member |
| PATCH | `/businesses/{business_id}/offers/{offer_id}` | Edit an offer | Authorized member |
| POST | `/businesses/{business_id}/offers/{offer_id}/publish` | Publish an offer | Authorized member |
| POST | `/businesses/{business_id}/offers/{offer_id}/pause` | Pause an offer | Authorized member |
| POST | `/businesses/{business_id}/offers/{offer_id}/deactivate` | Deactivate an offer | Authorized member |

An offer represents a batch of equivalent Surprise Boxes at one price and pickup window. Customers choose the number of boxes, not individual dishes or products.

Proposed offer fields:

| Field | Type | Notes |
|---|---|---|
| `title` | string | Example: "Surprise Box — Bakery" |
| `description` | string | General description of the box and expected category/contents |
| `contents_disclaimer` | string | Explains that exact contents may vary |
| `allergen_information` | string | Required disclosure policy to be finalized |
| `dietary_information` | string | Optional structured or textual dietary information; requirements TBD |
| `price` | decimal string | Price per box |
| `currency` | string | ISO currency code |
| `available_quantity` | integer | Number of boxes available |
| `pickup_start` | datetime | Start of collection window |
| `pickup_end` | datetime | End of collection window |

The server validates that price is positive, quantity is a positive integer, and the pickup end is later than the pickup start. Published offer edits that affect paid reservations must not rewrite the price or terms already snapshotted on those reservations.

### Reservations and orders

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/reservations` | Reserve a quantity of one offer | Customer |
| GET | `/reservations` | List current customer's reservations | Customer |
| GET | `/reservations/{reservation_id}` | View own reservation | Customer or authorized business member |
| POST | `/reservations/{reservation_id}/cancel` | Request cancellation | Customer, subject to policy |
| GET | `/businesses/{business_id}/reservations` | List reservations for a business | Authorized member |

Proposed reservation request:

```json
{
  "offer_id": "uuid",
  "quantity": 2
}
```

The server must calculate the total using the current offer price, validate availability, and create the reservation atomically. The response should include the reservation ID, quantity, unit-price snapshot, total, currency, status, and any payment deadline.

**Important unresolved rule:** the exact stock-lock timing and unpaid reservation expiry are not finalized. The implementation must choose one consistent policy and protect it with database transactions/locking so concurrent requests cannot oversell the offer.

### Payments

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/reservations/{reservation_id}/payment-session` | Create or retrieve a payment session | Reservation owner |
| GET | `/reservations/{reservation_id}/payments` | View payment attempts for own reservation | Reservation owner |
| POST | `/payments/webhooks/{provider}` | Receive provider payment events | Payment provider |

The payment-session endpoint returns only the information the client needs to continue checkout, such as a provider checkout URL or client secret. The backend must verify provider webhook signatures and process duplicate events idempotently.

A client redirect or client-side success message must never be treated as proof of payment. The reservation becomes paid only after trusted provider confirmation.

Provider selection, supported methods, refund operations, and payout flows remain open. A separate refund resource may be added when those workflows are specified.

### Pickup and fulfilment

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/reservations/{reservation_id}/pickup-token` | Retrieve the customer's active pickup credential | Reservation owner |
| POST | `/businesses/{business_id}/pickup/verify` | Validate a presented code/QR payload | Authorized member |
| POST | `/businesses/{business_id}/pickup/complete` | Confirm handover and consume the token | Authorized member |

The pickup token should be unpredictable, stored as a hash where feasible, scoped to one reservation, and accepted only once. Verification and completion must be protected against concurrent requests and replay.

The API may combine verification and completion into one operation if the pilot workflow does not need a separate confirmation screen. That is an implementation decision, not a required extra step.

### Reviews

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/reservations/{reservation_id}/review` | Submit a review for a collected order | Reservation owner |
| GET | `/businesses/{business_id}/reviews` | View public reviews | Public |

A review is allowed only after successful collection. Enforce one review per reservation unless the product later defines an edit flow.

### Minimal administration

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/admin/businesses` | Review business accounts | Administrator |
| POST | `/admin/businesses/{business_id}/suspend` | Suspend a business | Administrator |
| GET | `/admin/offers` | Inspect offers | Administrator |
| POST | `/admin/offers/{offer_id}/deactivate` | Disable an offer | Administrator |
| GET | `/admin/reservations` | Inspect reservations and statuses | Administrator |
| GET | `/admin/reservations/{reservation_id}` | Inspect a reservation and its events | Administrator |

Admin actions should be audited. The initial pilot may use a very small internal interface or restricted admin tooling rather than a full dashboard.

## 4. Example response shapes

These are illustrative contracts, not live API responses.

### Offer summary

```json
{
  "id": "offer-uuid",
  "business": {
    "id": "business-uuid",
    "name": "Example Bakery"
  },
  "title": "Surprise Box — Bakery",
  "description": "A selection of unsold bakery items from the day.",
  "contents_disclaimer": "Exact items vary depending on remaining stock.",
  "allergen_information": "See the business-provided allergen notice.",
  "price": "5.00",
  "currency": "EUR",
  "available_quantity": 4,
  "pickup_start": "2026-12-10T18:00:00Z",
  "pickup_end": "2026-12-10T19:00:00Z",
  "status": "published"
}
```

### Reservation response

```json
{
  "id": "reservation-uuid",
  "offer_id": "offer-uuid",
  "quantity": 2,
  "unit_price": "5.00",
  "total_amount": "10.00",
  "currency": "EUR",
  "status": "pending_payment",
  "payment_deadline": "2026-12-10T17:45:00Z"
}
```

The payment deadline field is conditional on the final reservation policy. The example timestamp and amounts are illustrative only.

## 5. Error handling

Use a consistent error response:

```json
{
  "error": {
    "code": "OFFER_SOLD_OUT",
    "message": "This offer is no longer available.",
    "details": {}
  }
}
```

Suggested HTTP status mapping:

| Status | Use |
|---|---|
| 400 | Invalid request or invalid state transition |
| 401 | Missing or invalid authentication |
| 403 | Authenticated user lacks permission |
| 404 | Resource does not exist or is not visible to the caller |
| 409 | Conflict, such as insufficient stock or an already-used pickup token |
| 422 | Request fields fail validation |
| 429 | Rate limit exceeded |
| 500 | Unexpected server error |
| 502/503 | Upstream payment provider unavailable or temporarily failing |

Clients should branch on stable machine-readable error codes, not parse human-readable messages.

## 6. Cross-cutting technical requirements

- **Authorization:** enforce ownership and business membership on every protected resource.
- **Idempotency:** prevent duplicate reservations, payment sessions, and webhook side effects when requests are retried.
- **Concurrency:** allocate stock atomically and consume pickup tokens atomically.
- **Auditability:** record important state changes, payment events, cancellations, and admin actions.
- **Data minimization:** return only fields needed by the caller; never expose password hashes, token hashes, provider secrets, or internal risk signals.
- **Validation:** validate quantities, currency, price, pickup windows, and state transitions server-side.
- **Pagination:** use a stable pagination contract for all potentially large lists.
- **Observability:** attach request/correlation IDs to logs and error responses without leaking personal or payment data.

## 7. Decisions required before implementation

1. Authentication method, email verification, and password recovery.
2. Whether public browsing is available without an account.
3. Pilot currency and supported payment methods/provider.
4. Reservation stock-lock timing, expiry duration, and retry policy.
5. Cancellation, refund, no-show, late pickup, and failed-fulfilment rules.
6. Required Surprise Box contents and allergen disclosures.
7. Whether pickup verification and completion are separate actions.
8. Business onboarding and member permission levels.
9. API naming convention: `Reservation` versus `Order`.

## 8. Suggested implementation sequence

1. Define Pydantic request/response schemas and shared error format.
2. Implement authentication and authorization dependencies.
3. Implement business profile and membership operations.
4. Implement Surprise Box offer CRUD and public discovery.
5. Implement transactional reservation and stock allocation.
6. Integrate payment-session creation and verified webhooks.
7. Implement one-time pickup verification and collection.
8. Add reviews and minimal administration.
9. Add integration tests for concurrency, retries, authorization, and failed payment/fulfilment paths.

The API should stay focused on the Surprise Box purchase-and-pickup journey. Features outside that journey should not expand the initial contract without evidence from the pilot.
