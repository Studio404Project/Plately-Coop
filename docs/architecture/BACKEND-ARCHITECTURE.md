# Plately — Backend Architecture

> **Status:** Proposed architecture for MVP  
> **Scope:** Initial MVP  
> **Runtime baseline:** Python 3.12  
> **API framework:** FastAPI  
> **Related documents:** [MVP Scope](../MVP-SCOPE.md) · [ER Diagram](../diagrams/ER-DIAGRAM.md) · [REST API Design](../diagrams/API-DESIGN.md)

## 1. Architecture goals

The backend must support the complete MVP transaction:

1. A business publishes a Surprise Box offer.
2. A customer discovers available offers.
3. The customer reserves one or more boxes.
4. The customer pays through an external payment provider.
5. The customer receives a pickup credential.
6. The business verifies the credential and confirms handover.

The architecture should prioritize:

- Correct stock allocation under concurrent reservations.
- Reliable payment confirmation and idempotent event processing.
- Clear authorization boundaries between customers, businesses, and administrators.
- A small codebase that is easy to test and operate.
- The ability to add features without prematurely splitting the application into services.

## 2. Architectural style

**Recommendation: modular monolith.**

Run one FastAPI application and one primary relational database. Organize the code by business domain so that modules have explicit responsibilities and can be tested independently.

A modular monolith is appropriate for the first pilot because it avoids distributed-system complexity while preserving boundaries between identity, businesses, offers, reservations, payments, and fulfilment.

Do not introduce microservices, message brokers, Kubernetes, or a distributed cache for the initial MVP unless measured requirements justify them.

## 3. Proposed technology stack

| Layer | Proposed technology | Reason / notes |
|---|---|---|
| Language | Python 3.12 | Matches the repository's current README baseline. |
| HTTP API | FastAPI | Already used by the existing backend entry point. |
| Validation | Pydantic v2 | Request and response schemas, settings validation. |
| Database | PostgreSQL | Transactions, constraints, relational data integrity. |
| ORM | SQLAlchemy 2.x | Explicit database models and transaction handling. |
| Migrations | Alembic | Versioned schema changes. |
| Authentication | To be selected | Prefer a well-maintained password-hashing and token approach; do not implement cryptography manually. |
| Tests | pytest + HTTPX | Unit and API/integration testing. |
| ASGI server | Uvicorn | Local development and deployment runtime. |
| Configuration | pydantic-settings | Environment-based configuration and validation. |
| Containers | Docker Compose (development) | Reproducible local API + PostgreSQL environment. |

The table is a proposal, not a record of installed dependencies. Payment provider, hosting platform, email provider, and production deployment target remain undecided.

## 4. High-level component view

```mermaid
flowchart TB
    Client["Customer / Business Web or Mobile Client"]
    Admin["Admin Interface"]
    API["FastAPI Application"]

    subgraph Modules["Application Modules"]
        Auth["Identity & Access"]
        Business["Businesses"]
        Offers["Surprise Box Offers"]
        Reservations["Reservations & Stock"]
        Payments["Payments"]
        Fulfilment["Pickup & Fulfilment"]
        Reviews["Reviews"]
        AdminOps["Administration"]
    end

    DB[("PostgreSQL")]
    Provider["External Payment Provider"]

    Client --> API
    Admin --> API
    API --> Auth
    API --> Business
    API --> Offers
    API --> Reservations
    API --> Payments
    API --> Fulfilment
    API --> Reviews
    API --> AdminOps

    Auth --> DB
    Business --> DB
    Offers --> DB
    Reservations --> DB
    Payments --> DB
    Fulfilment --> DB
    Reviews --> DB
    AdminOps --> DB

    Payments <--> Provider
```

The diagram is logical: modules are Python packages inside one deployable application, not separate network services.

## 5. Proposed backend directory structure

The current `backend/app.py` is a minimal FastAPI entry point. The following structure is a target layout to introduce incrementally:

```text
backend/
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   ├── exceptions.py
│   │   └── logging.py
│   ├── db/
│   │   ├── base.py
│   │   ├── session.py
│   │   └── migrations/
│   ├── api/
│   │   ├── deps.py
│   │   └── v1/
│   │       ├── router.py
│   │       └── endpoints/
│   ├── modules/
│   │   ├── identity/
│   │   │   ├── models.py
│   │   │   ├── schemas.py
│   │   │   ├── repository.py
│   │   │   ├── service.py
│   │   │   └── router.py
│   │   ├── businesses/
│   │   ├── offers/
│   │   ├── reservations/
│   │   ├── payments/
│   │   ├── fulfilment/
│   │   ├── reviews/
│   │   └── administration/
│   └── integrations/
│       └── payments/
├── tests/
│   ├── unit/
│   └── integration/
├── alembic.ini
├── pyproject.toml
├── Dockerfile
└── .env.example
```

Each domain module may contain:

- `models.py`: SQLAlchemy persistence models.
- `schemas.py`: Pydantic request/response schemas.
- `repository.py`: database queries and persistence operations.
- `service.py`: business rules and transaction orchestration.
- `router.py`: HTTP endpoints for the domain.

Do not create empty files for every possible future feature at once. Add modules as their functionality is implemented. The structure is a target, not a requirement to build the entire tree in one commit.

## 6. Responsibilities and boundaries

| Module | Owns | Must not own |
|---|---|---|
| Identity | Users, authentication, sessions, account status | Business-specific permissions without membership context |
| Businesses | Business profiles, memberships, onboarding status | Offer stock or payment processing |
| Offers | Surprise Box descriptions, prices, pickup windows, publication status | Reservation payment state |
| Reservations | Customer reservation, quantity allocation, expiry, order lifecycle | Provider-specific payment implementation |
| Payments | Payment attempts, provider integration, webhook verification, payment state | Directly changing stock without reservation rules |
| Fulfilment | Pickup tokens, token validation, collection confirmation | Payment-provider secrets or checkout |
| Reviews | Reviews and moderation state | Creating or completing reservations |
| Administration | Moderation and support operations | Bypassing domain validation and audit rules |

Modules may call each other's service interfaces. Avoid direct access to another module's internal repository or private implementation details.

## 7. Critical transaction boundaries

### 7.1 Stock allocation

Reservation creation must be atomic.

The service should:

1. Start a database transaction.
2. Lock or conditionally update the relevant offer stock.
3. Verify that the offer is published, within its sale/pickup rules, and has enough available boxes.
4. Allocate the requested quantity according to the selected reservation policy.
5. Create the reservation with a price and currency snapshot.
6. Commit the transaction.

If any check fails, roll back the transaction. Concurrent requests must not reserve more boxes than are available.

The exact moment stock is allocated (reservation creation versus another checkout milestone), unpaid reservation expiry, and stock release policy remain product decisions. PostgreSQL row-level locking or a conditional atomic update are implementation options; choose and test one approach.

### 7.2 Payment confirmation

The payment module should:

1. Create a payment attempt for an eligible reservation.
2. Initiate checkout with the selected provider.
3. Receive the provider webhook.
4. Verify its signature and authenticity.
5. Deduplicate provider event IDs or otherwise process events idempotently.
6. Update payment and reservation states in a transaction.
7. Ensure a late, duplicate, or out-of-order event cannot incorrectly revive an expired or cancelled reservation.

The client redirect is not proof of payment. Only a verified provider event or an explicitly verified provider API result can establish success.

### 7.3 Pickup completion

Pickup completion should be atomic:

1. Authenticate the business member.
2. Verify that the member can manage the business associated with the reservation.
3. Validate that the reservation is paid and eligible for collection.
4. Validate that the pickup token belongs to that reservation, is active, and has not been consumed.
5. Mark the token as used and the reservation as collected in the same transaction.

A token must not be accepted twice, including when two staff members scan it concurrently.

## 8. Dependency direction

Expected request flow:

```text
HTTP Router
    ↓
Application Service
    ↓
Domain Rules + Repository Interfaces
    ↓
SQLAlchemy / PostgreSQL
```

External integrations are called through dedicated adapters:

```text
Payment Service
    ↓
Payment Provider Interface
    ↓
Provider-specific Adapter
    ↓
External Payment API
```

Routers should remain thin: parse and validate input, obtain the authenticated principal, call a service, and return a response schema. Business rules belong in services/domain logic, not in route handlers or frontend code.

## 9. Configuration and secrets

- Keep credentials and environment-specific values outside source control.
- Commit an `.env.example` containing variable names and safe placeholders only.
- Validate required settings at application startup.
- Use separate database credentials for development, testing, and production.
- Never expose payment-provider secrets, password hashes, access tokens, or pickup-token hashes in API responses or logs.
- Rotate secrets if they are ever committed accidentally.

Exact deployment secret management is hosting-dependent and remains undecided.

## 10. Testing strategy

### Unit tests

- Offer publication and status rules.
- Reservation quantity and price calculations.
- Reservation and order state transitions.
- Authorization policy decisions.
- Pickup-token generation and validation rules.

### Integration tests

- Database transaction and stock allocation behaviour.
- Concurrent reservations for the last available box.
- Reservation expiry and stock release.
- Payment webhook signature verification and duplicate event handling.
- Failed, delayed, and out-of-order payment events.
- One-time pickup-token consumption under concurrent requests.
- Business-member isolation and customer ownership checks.

### API tests

- Request validation and response contracts.
- Authentication and authorization status codes.
- Pagination and filtering.
- Stable error response format.

Use a separate test database. Tests must not call a live payment provider; use a test mode or deterministic fake adapter.

## 11. Deployment shape for the MVP

Proposed initial deployment:

```mermaid
flowchart TB
    Internet["Internet"]
    Proxy["HTTPS Reverse Proxy / Platform Ingress"]
    API["Plately FastAPI Container"]
    DB[("Managed PostgreSQL or PostgreSQL Container")]
    Payment["External Payment Provider"]

    Internet --> Proxy
    Proxy --> API
    API <--> DB
    API <--> Payment
```

For local development, Docker Compose can run the API and PostgreSQL. For production, prefer a managed PostgreSQL service where practical and deploy the API as one application instance initially.

Backups, migrations, health checks, structured logs, monitoring, TLS, and restore testing are required before a public pilot. The specific hosting provider and topology are not selected here.

## 12. Decisions still open

1. Authentication strategy, account verification, and password recovery.
2. Payment provider and webhook contract.
3. Reservation stock-lock timing and unpaid expiry policy.
4. Refund and payout workflows.
5. Hosting provider and production database arrangement.
6. Email/SMS provider and notification scope.
7. Whether geospatial search needs PostGIS in the first pilot or can start with simpler location filtering.
8. Data retention, privacy, and operational access requirements for the initial market.

## 13. Implementation sequence

1. Establish project packaging, settings, and application entry point.
2. Add PostgreSQL connection management and Alembic migrations.
3. Implement identity and authorization foundations.
4. Implement business profiles and memberships.
5. Implement Surprise Box offers and discovery.
6. Implement transactional reservations and stock protection.
7. Add payment-provider adapter and verified webhook processing.
8. Add pickup-token lifecycle and collection.
9. Add reviews and minimal administration.
10. Add deployment, monitoring, backup, and recovery procedures.

## 14. Architecture decision summary

| Decision | Current proposal | Status |
|---|---|---|
| Application style | Modular monolith | Recommended |
| API framework | FastAPI | Existing project choice |
| Language baseline | Python 3.12 | Existing README baseline |
| Database | PostgreSQL | Proposed |
| ORM | SQLAlchemy 2.x | Proposed |
| Migrations | Alembic | Proposed |
| Validation | Pydantic v2 | Proposed |
| Cache / broker | None initially | Deliberately deferred |
| Microservices | Not for MVP | Deliberately deferred |
| Deployment | One API application + PostgreSQL | Proposed |

This architecture should evolve in response to real pilot requirements and measured bottlenecks, not hypothetical scale.
