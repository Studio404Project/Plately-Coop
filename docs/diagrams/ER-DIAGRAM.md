# Plately — Initial Data Model (ER Diagram)

> **Status:** Draft for technical discussion  
> **Scope:** Initial MVP  
> **Related documents:** [MVP Scope](../MVP-SCOPE.md) · [MVP Use Cases](USE-CASES.md)

## 1. Purpose and modelling assumptions

This document proposes the first logical data model for the Plately MVP. It is a starting point for API and database design, not a finalized database schema.

The model covers the minimum path from publishing a surplus-food offer to reservation, payment, pickup, and review.

Key modelling choices:

- A `User` is an authenticated person. A person may act as a customer and may also be associated with one or more businesses; authorization must be based on explicit permissions, not only on a client-supplied role.
- `BusinessMember` connects users to businesses and supports ownership or staff access without duplicating user accounts.
- `Reservation` represents the customer's order for a quantity of one offer. The name can be revisited if the product vocabulary settles on `Order`.
- `Payment` is separate from `Reservation` because payment processing and fulfilment have different lifecycles. The model allows multiple payment attempts for one reservation.
- `PickupToken` is separate so it can be uniquely identified, expired or consumed without exposing internal reservation identifiers.
- A review belongs to a completed reservation and is authored by the customer who made it.

## 2. Entity relationship diagram

```mermaid
erDiagram
    USER ||--o{ BUSINESS_MEMBER : "has business access"
    BUSINESS ||--o{ BUSINESS_MEMBER : "has members"
    BUSINESS ||--o{ OFFER : publishes
    USER ||--o{ RESERVATION : places
    OFFER ||--o{ RESERVATION : receives
    RESERVATION ||--o{ PAYMENT : has_attempts
    RESERVATION ||--o| PICKUP_TOKEN : receives
    RESERVATION ||--o| REVIEW : may_receive

    USER {
        uuid id PK
        string email UK
        string password_hash
        string display_name
        string account_status
        datetime created_at
        datetime updated_at
    }

    BUSINESS {
        uuid id PK
        string name
        string description
        string address
        decimal latitude
        decimal longitude
        string contact_details
        string business_status
        datetime created_at
        datetime updated_at
    }

    BUSINESS_MEMBER {
        uuid id PK
        uuid user_id FK
        uuid business_id FK
        string membership_role
        string membership_status
        datetime created_at
    }

    OFFER {
        uuid id PK
        uuid business_id FK
        string title
        string description
        string contents_disclaimer
        string allergen_information
        string dietary_information
        decimal price
        string currency
        int available_quantity
        datetime pickup_start
        datetime pickup_end
        string offer_status
        datetime created_at
        datetime updated_at
    }

    RESERVATION {
        uuid id PK
        uuid customer_id FK
        uuid offer_id FK
        int quantity
        decimal unit_price_snapshot
        decimal total_amount
        string currency
        string reservation_status
        datetime created_at
        datetime expires_at
        datetime collected_at
    }

    PAYMENT {
        uuid id PK
        uuid reservation_id FK
        string provider
        string provider_payment_id
        decimal amount
        string currency
        string payment_status
        datetime created_at
        datetime confirmed_at
    }

    PICKUP_TOKEN {
        uuid id PK
        uuid reservation_id FK
        string token_hash UK
        datetime expires_at
        datetime used_at
        string token_status
        datetime created_at
    }

    REVIEW {
        uuid id PK
        uuid reservation_id FK
        uuid customer_id FK
        int rating
        string comment
        string review_status
        datetime created_at
    }
```

## 3. Entity responsibilities

| Entity | Responsibility |
|---|---|
| `User` | Authentication and basic customer identity. |
| `Business` | Public business profile and location used for offer discovery. |
| `BusinessMember` | Access relationship between a user and a business. |
| `Offer` | A published Surprise Box offer, its price per box, available box count, general contents description, and pickup window. |
| `Reservation` | Customer's selected quantity and the commercial snapshot at reservation time. |
| `Payment` | Payment attempt and verified provider outcome. |
| `PickupToken` | One-time credential used by a business to validate collection. |
| `Review` | Customer feedback associated with a fulfilled reservation. |

## 4. Important integrity rules

These rules should be enforced by the backend and, where possible, database constraints or transactions.

1. An offer belongs to exactly one business.
2. A reservation refers to exactly one customer and one offer.
3. Reservation quantity must be greater than zero.
4. The total amount must be calculated server-side from the reserved quantity and the price snapshot.
5. The price and currency used for a reservation must remain stable even if the offer is edited later.
6. Stock allocation must be atomic so concurrent reservations cannot oversell an offer.
7. A payment is successful only after verified confirmation from the payment provider.
8. A pickup token must be unique, linked to one reservation, and accepted no more than once.
9. A reservation can be marked collected only after the business is authorized to manage the associated offer and the token is valid.
10. A review can be created only by the customer who placed the reservation, and only after successful collection.
11. Business members may access only the business records permitted by their membership and role.

## 5. Proposed status fields

The exact enum values and transition rules must be aligned with the order lifecycle document before implementation.

| Entity | Illustrative statuses |
|---|---|
| `User` | `active`, `suspended`, `disabled` |
| `Business` | `pending_review`, `active`, `suspended`, `disabled` |
| `BusinessMember` | `invited`, `active`, `revoked` |
| `Offer` | `draft`, `published`, `paused`, `sold_out`, `expired`, `deactivated` |
| `Reservation` | `pending_payment`, `paid`, `payment_failed`, `expired`, `collected`, `cancelled`, `fulfilment_issue` |
| `Payment` | `pending`, `succeeded`, `failed`, `cancelled`, `refunded` |
| `PickupToken` | `active`, `used`, `expired`, `revoked` |
| `Review` | `visible`, `hidden`, `flagged` |

These are proposed labels, not approved business rules. In particular, refund handling may require additional payment states or a separate refund entity once the payment provider and refund workflow are selected.

## 6. Decisions still open

The MVP Scope intentionally leaves several product rules unresolved. They affect the final schema:

- **Surprise Box details:** the initial format is decided: each offer sells a number of Surprise Boxes, not individually selectable menu items. The exact combination may vary. The required level of detail for contents, ingredients, allergens, and dietary information remains open.
- **Offer structure:** the current model keeps the box description on `Offer`; an `OfferItem` entity is not part of the initial MVP unless research shows that customers need item-level contents.
- **Stock reservation:** whether available quantity is reduced at reservation creation, payment initiation, or payment confirmation; how expired or failed reservations release stock.
- **Multiple units:** whether one reservation may contain several units of the same offer. This draft assumes yes through `quantity`.
- **Payment retries:** whether multiple payment attempts are allowed and how duplicate provider callbacks are handled.
- **Refunds:** whether a separate `Refund` entity is needed to track partial refunds, provider references, and refund status.
- **Pickup token:** whether the token is a QR payload, short code, or both; its expiry and regeneration rules.
- **Business access:** whether one user can manage multiple businesses and whether each business can have multiple staff members. This draft supports both.
- **Reviews:** whether only a rating is required or whether written comments and moderation are part of the pilot.

## 7. Suggested next technical steps

1. Confirm the remaining unresolved product rules that change the data model.
2. Decide whether `Reservation` should be named `Order` in the domain and API.
3. Select the database and map these logical entities to concrete tables, indexes, constraints, and migrations.
4. Define API contracts for offer publication, reservation, payment confirmation, pickup verification, and review submission.
5. Specify transaction boundaries for stock allocation and one-time pickup-token consumption.

The schema should remain deliberately small until interviews and pilot requirements justify additional entities.
