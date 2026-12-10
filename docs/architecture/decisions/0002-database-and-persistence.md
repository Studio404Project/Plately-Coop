# ADR 0002: PostgreSQL and Database Persistence

- **Status:** Proposed
- **Date:** 2026-12-10
- **Decision owners:** Plately project team

## Context

Plately stores related business entities and must preserve transactional consistency across offers, available box quantities, reservations, payments, and pickup completion.

The data model also needs constraints, migrations, and reliable concurrent updates to prevent overselling.

## Options considered

1. **PostgreSQL with SQLAlchemy and Alembic.**
2. Another relational database with its corresponding ORM and migration tooling.
3. A document database as the primary store.

## Recommendation

Use the following proposed persistence stack:

- **PostgreSQL** as the primary relational database.
- **SQLAlchemy 2.x** for persistence models and explicit transaction handling.
- **Alembic** for versioned schema migrations.
- Separate test database configuration for automated tests.

Use database constraints and transactions for invariants wherever practical. Stock allocation must use a concurrency-safe strategy, such as row-level locking or a conditional atomic update, selected and tested during implementation.

Do not add PostGIS solely by assumption. First establish whether the pilot's nearby-offer search requires database-native geospatial queries; simpler geographic filtering may be sufficient initially.

## Consequences

### Positive

- Strong relational integrity and transaction support.
- Suitable for reservation and payment state consistency.
- Mature ecosystem and tooling.

### Negative

- Requires database operations, migrations, backups, and restore procedures.
- ORM and migration conventions must be maintained.
- Advanced geographic search may require additional design and possibly PostGIS.

## Revisit when

Revisit if hosting constraints, operational expertise, geographic-search requirements, or measured query patterns materially change the trade-offs.
