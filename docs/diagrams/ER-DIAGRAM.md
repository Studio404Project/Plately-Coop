# Plately — Initial Data Model

> Status: Draft for technical discussion. Related: [MVP Scope](../MVP-SCOPE.md) · [Use Cases](USE-CASES.md)

## 1. Modelling assumptions
The model covers business profiles, Surprise Box publication, discovery, QR-based purchase attribution, analytics, and internal points accounting. There is no reservation, order, checkout, food-payment, or pickup-token entity. Customers buy directly from the business. QR confirmation records a staff-confirmed attribution event.

## 2. ER diagram

```mermaid
erDiagram
  USER ||--o{ BUSINESS_MEMBER : access
  BUSINESS ||--o{ BUSINESS_MEMBER : members
  BUSINESS ||--o{ OFFER : publishes
  USER ||--o{ PURCHASE_EVENT : presents
  BUSINESS ||--o{ PURCHASE_EVENT : confirms
  OFFER o|--o{ PURCHASE_EVENT : attributed_to
  USER ||--o| POINTS_ACCOUNT : owns
  POINTS_ACCOUNT ||--o{ POINTS_LEDGER_ENTRY : records
  PURCHASE_EVENT o|--o{ POINTS_LEDGER_ENTRY : accrues

  USER {
    uuid id PK
    string email UK
    string password_hash
    string display_name
    string account_status
  }
  BUSINESS {
    uuid id PK
    string name
    string address
    decimal latitude
    decimal longitude
    string business_status
  }
  BUSINESS_MEMBER {
    uuid id PK
    uuid user_id FK
    uuid business_id FK
    string membership_role
    string membership_status
  }
  OFFER {
    uuid id PK
    uuid business_id FK
    string title
    string description
    string allergen_information
    decimal price_per_box
    string currency
    int indicative_quantity
    datetime available_from
    datetime available_until
    string offer_status
  }
  PURCHASE_EVENT {
    uuid id PK
    uuid user_id FK
    uuid business_id FK
    uuid offer_id FK
    uuid confirmed_by_member_id FK
    int reported_box_quantity
    string event_status
    datetime confirmed_at
  }
  POINTS_ACCOUNT {
    uuid id PK
    uuid user_id FK
    int current_balance
    string account_status
  }
  POINTS_LEDGER_ENTRY {
    uuid id PK
    uuid points_account_id FK
    uuid purchase_event_id FK
    int points_delta
    string entry_type
    string idempotency_key UK
    datetime created_at
  }
```

## 3. Entity responsibilities

| Entity | Responsibility |
|---|---|
| User | Customer identity. |
| Business | Public business profile and location. |
| BusinessMember | Owner/staff access. |
| Offer | Surprise Box offer, price, indicative quantity, description, and availability. |
| PurchaseEvent | Staff-confirmed attributed purchase, reported quantity, business, user, and confirmer. |
| PointsAccount | Internal points balance; no MVP redemption. |
| PointsLedgerEntry | Auditable accrual/correction entries and duplicate prevention. |

## 4. Integrity rules
1. Each offer belongs to one business and represents a batch of Surprise Boxes, not individually selectable dishes.
2. Displayed quantity is indicative, not a transactional stock counter.
3. Plately does not reserve or allocate boxes; the business controls actual stock and sales.
4. Plately imposes no per-customer quantity cap.
5. A purchase event requires explicit confirmation by an authorized business member.
6. A QR scan alone is not proof of purchase.
7. Record confirmer, business, user, timestamp, and reported quantity.
8. Prevent duplicate event submissions and duplicate points accrual.
9. Points are internal accounting units only: no cash value, transfer, or redemption is promised.
10. Correct points with compensating ledger entries; do not silently rewrite history.

## 5. Illustrative statuses

| Entity | Statuses |
|---|---|
| User | active, suspended, disabled |
| Business | pending_review, active, suspended, disabled |
| BusinessMember | invited, active, revoked |
| Offer | draft, published, paused, sold_out, completed, deactivated |
| PurchaseEvent | confirmed, reversed, flagged |
| PointsAccount | active, disabled |

## 6. Future Rewards
Points may accrue in the background from confirmed events while the balance remains hidden in the initial UI. Keep accrual auditable and reproducible. A future Rewards release requires a separate decision on funding, partner obligations, redemption, expiry, fraud, and user communication. No monetary value or redeemability is promised in the MVP.

## 7. Open decisions
- Required contents/allergen fields.
- Whether purchase events must reference a specific offer.
- Quantity confirmation UX and corrections.
- QR expiry, rotation, and replay protection.
- Points accrual and reversal policy.
- Subscription plans and billing entities.
- Privacy and retention.

Do not add a reservation/order/payment subsystem unless the product direction changes.
