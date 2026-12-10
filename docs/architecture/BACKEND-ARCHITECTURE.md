# Plately — Backend Architecture

> Status: Proposed architecture for MVP · Python 3.12 · FastAPI  
> Related: [MVP Scope](../MVP-SCOPE.md) · [ER Diagram](../diagrams/ER-DIAGRAM.md) · [REST API](../diagrams/API-DESIGN.md)

## 1. Architecture goals
Support business profiles, Surprise Box publication, nearby discovery, personal QR credentials, staff-confirmed purchase attribution, internal points accounting, business analytics, and later subscription/promotion management.

The backend does not manage food checkout, reservations, orders, stock allocation, refunds, or pickup fulfilment. Customers pay businesses directly.

## 2. Style
**Modular monolith**: one FastAPI application and one relational database, organized by domain. Avoid microservices, message brokers, Kubernetes, and distributed cache for the MVP unless pilot evidence justifies them.

## 3. Proposed stack

| Layer | Proposal | Notes |
|---|---|---|
| Language | Python 3.12 | README baseline |
| API | FastAPI | Existing entry point |
| Validation | Pydantic v2 | Schemas |
| Database | PostgreSQL | Relational integrity |
| ORM | SQLAlchemy 2.x | Persistence |
| Migrations | Alembic | Schema versioning |
| Authentication | To be selected | Use maintained security libraries |
| Tests | pytest + HTTPX | Unit/API/integration |
| Server | Uvicorn | ASGI |
| Configuration | pydantic-settings | Environment settings |
| Local containers | Docker Compose | API + database |

These are proposals, not claims about installed dependencies. Billing provider, hosting, email provider, and production topology remain undecided.

## 4. Component view

```mermaid
flowchart TB
  Client["Customer App / Web"]
  Dashboard["Business Dashboard"]
  Admin["Admin Interface"]
  API["FastAPI"]
  subgraph Modules
    Identity["Identity"]
    Businesses["Businesses"]
    Offers["Surprise Box Offers"]
    Attribution["QR & Purchase Attribution"]
    Points["Points Ledger"]
    Analytics["Business Analytics"]
    Subscriptions["Subscriptions & Promotions"]
    AdminOps["Administration"]
  end
  DB[("PostgreSQL")]
  Client --> API
  Dashboard --> API
  Admin --> API
  API --> Identity
  API --> Businesses
  API --> Offers
  API --> Attribution
  API --> Points
  API --> Analytics
  API --> Subscriptions
  API --> AdminOps
  Identity --> DB
  Businesses --> DB
  Offers --> DB
  Attribution --> DB
  Points --> DB
  Analytics --> DB
  Subscriptions --> DB
  AdminOps --> DB
```

## 5. Target package structure

```text
backend/app/
  main.py
  core/
  db/
  api/v1/
  modules/
    identity/
    businesses/
    offers/
    purchase_attribution/
    points/
    analytics/
    subscriptions/
    administration/
  integrations/
    billing/
backend/tests/
  unit/
  integration/
```

Add modules incrementally; this is a target, not a requirement to create empty packages immediately.

## 6. Module boundaries

| Module | Owns |
|---|---|
| Identity | Users, authentication, sessions |
| Businesses | Profiles, memberships, onboarding |
| Offers | Surprise Box descriptions, prices, indicative quantity, availability/status |
| Purchase attribution | QR validation, staff-confirmed purchase events, idempotency |
| Points | Internal ledger, accrual, correction; no MVP redemption |
| Analytics | Views, interactions, attributed events; not complete sales accounting |
| Subscriptions | Business plans and billing when selected |
| Administration | Moderation, audit, support |

## 7. Critical transaction boundaries

### Offer availability
Quantity is indicative. Plately does not lock or allocate physical stock. The business controls actual inventory and must mark offers sold out, paused, or completed. No reservation concurrency or stock-release logic is required.

### QR purchase attribution
1. Authenticate staff and verify business membership/permission.
2. Validate customer QR credential.
3. Collect reported box quantity and optional offer reference.
4. Require explicit staff confirmation of an on-site purchase.
5. Record an auditable event: user, business, staff member, timestamp, and reported quantity.
6. Apply idempotent points accrual if eligible.

A QR scan alone is not a purchase. Staff confirmation is an attribution signal, not independent POS proof. Prevent replay and duplicate processing.

### Points ledger
Points may accrue in the background while hidden in the initial UI. Use ledger entries with a unique idempotency key tied to the source event. Corrections use compensating entries. Points have no promised cash value or redemption in the MVP.

### Subscription billing
Business subscription billing is separate from food purchases. Select a provider and implement invoices, renewals, cancellations, and failed-payment handling only after commercial terms are approved.

## 8. Security and privacy
- Keep secrets outside source control.
- Protect QR credentials; do not encode internal IDs or personal data.
- Apply expiry/rotation and replay protection.
- Restrict staff to their own business.
- Audit offer changes, purchase confirmations, points accrual/corrections, and admin actions.
- Minimize personal data and define retention before public launch.

## 9. Testing
Unit tests: offer status rules, QR generation/expiry, membership authorization, purchase-event validation, duplicate prevention, points accrual/correction.

Integration tests: repeated/concurrent QR confirmation, cross-business access denial, duplicate points prevention, offer filtering, ledger consistency. Billing webhook tests only after billing exists.

## 10. Decisions still open
Authentication; QR lifecycle and UX; offer quantity semantics; purchase-event corrections; points accrual formula; subscription tiers/prices/provider; promotion formats; hosting; privacy and retention.

## 11. Implementation order
1. Packaging, settings, database, migrations.
2. Identity and business membership.
3. Business profiles and Surprise Box offers.
4. Public discovery.
5. Personal QR and staff scanning.
6. Purchase-event confirmation, audit, points ledger.
7. Basic analytics.
8. Subscription/promotion billing after commercial decisions.
9. Deployment, monitoring, backups, recovery.

## 12. Architecture summary

| Decision | Proposal | Status |
|---|---|---|
| Application | Modular monolith | Recommended |
| API | FastAPI | Existing choice |
| Language | Python 3.12 | README baseline |
| Database | PostgreSQL | Proposed |
| ORM | SQLAlchemy 2.x | Proposed |
| Migrations | Alembic | Proposed |
| Cache/broker | None initially | Deferred |
| Microservices | Not for MVP | Deferred |
