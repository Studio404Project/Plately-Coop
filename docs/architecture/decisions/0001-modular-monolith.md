# ADR 0001: Modular Monolith for the MVP

- **Status:** Proposed
- **Date:** 2026-12-10
- **Decision owners:** Plately project team

## Context

The MVP needs one coherent transaction across offer discovery, reservation, payment, and pickup. The project is at the planning stage, with a minimal FastAPI backend and no established production load or independently scaling subsystems.

The team needs clear domain boundaries without taking on unnecessary deployment and distributed-systems overhead.

## Options considered

1. **Modular monolith:** one deployable application, internally divided by business domains.
2. **Microservices:** independently deployed services communicating over network APIs or messaging.
3. **Unstructured monolith:** one application without enforced module boundaries.

## Recommendation

Use a **modular monolith** for the initial MVP:

- One FastAPI application and one primary relational database.
- Separate application modules for identity, businesses, offers, reservations, payments, fulfilment, reviews, and administration.
- Modules interact through explicit service interfaces.
- Keep provider-specific integrations behind adapters.
- Avoid direct access to another module's internal repositories.

Do not introduce microservices, a message broker, Kubernetes, or a distributed cache unless real operational or scaling requirements justify them.

## Consequences

### Positive

- Simpler local development, deployment, debugging, and testing.
- Database transactions can protect stock allocation and order state changes.
- Domain boundaries provide a path to later extraction if a genuine need appears.

### Negative

- Module boundaries require discipline; a monolith can still become tightly coupled.
- All modules share one deployment and runtime.
- A failure or resource bottleneck in the application can affect the whole product.

## Revisit when

Reconsider this decision only when measured scale, team ownership, deployment independence, or reliability requirements make a separate service materially beneficial.
