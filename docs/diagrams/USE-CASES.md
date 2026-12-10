# Plately — MVP Use Case Diagram

> **Status:** Draft  
> **Scope:** Initial MVP  
> **Related document:** [MVP Scope](../MVP-SCOPE.md)  
> **Notation:** Mermaid flowchart arranged as a UML use-case-style overview. Mermaid does not provide a native UML use-case diagram syntax.

## 1. Actors and use cases

This diagram shows the main actors and the capabilities included in the MVP. It intentionally excludes features marked out of scope in the MVP Scope document.

```mermaid
flowchart LR
    Customer([Customer])
    Business([Business Partner])
    Admin([Administrator])

    subgraph Plately["Plately Platform"]
        direction TB

        subgraph CustomerCases["Customer use cases"]
            UC1([Register / log in])
            UC2([Browse nearby offers])
            UC3([View offer details])
            UC4([Reserve offer quantity])
            UC5([View reservation and pickup code])
            UC7([Present pickup code])
            UC8([Review completed order])
        end

        subgraph BusinessCases["Business use cases"]
            UB1([Manage business profile])
            UB2([Create and manage offers])
            UB3([Set quantity and pickup window])
            UB4([View reservations])
            UB5([Verify pickup code])
            UB6([Mark order as collected])
        end

        subgraph AdminCases["Administrator use cases"]
            UA1([Review accounts and offers])
            UA2([Disable account or offer])
            UA3([Inspect orders])
            UA4([Assist with support cases])
        end
    end

    Customer --- UC1
    Customer --- UC2
    Customer --- UC3
    Customer --- UC4
    Customer --- UC6
    Customer --- UC7
    Customer --- UC8

    Business --- UB1
    Business --- UB2
    Business --- UB3
    Business --- UB4
    Business --- UB5
    Business --- UB6

    Admin --- UA1
    Admin --- UA2
    Admin --- UA3
    Admin --- UA4

```

## 2. Main customer purchase scenario

The following sequence describes the expected successful path. Exceptional paths such as payment failure, expired reservation, cancellation, refund, and failed fulfilment remain subject to the product decisions listed in the MVP Scope.

```mermaid
sequenceDiagram
    actor Customer
    participant App as Plately
    participant Business as Business Partner
    
    Business->>App: Publish surplus offer
    Customer->>App: Browse nearby offers
    App-->>Customer: Display available offers
    Customer->>App: Open offer details
    Customer->>App: Select quantity and reserve
    App->>App: Atomically deduct reserved quantity from availability
    App-->>Customer: Confirm reservation and issue pickup token
    Customer->>Business: Present pickup token
    Business->>App: Verify reservation
    App-->>Business: Confirm valid reservation
    Business->>App: Mark reservation as collected
    App-->>Customer: Show completed reservation
    Customer->>App: Submit review
```

## 3. Order lifecycle

This is a proposed high-level state model for the MVP. It distinguishes payment from fulfilment so that a paid order is not automatically treated as collected.

```mermaid
stateDiagram-v2
    [*] --> Reserved: Reservation created; stock claimed
    Reserved --> Collected: Pickup verified and boxes handed over
    Reserved --> Cancelled: Cancellation accepted
    Reserved --> FulfilmentIssue: Business cannot fulfil reservation

    Cancelled --> [*]
    Collected --> [*]
    Cancelled --> [*]
    FulfilmentIssue --> [*]
```

**Open lifecycle decisions:**

- Which party can initiate cancellation and under what conditions.
- Whether and when a cancelled reservation's quantity returns to availability.
- How no-shows, late arrivals, and fulfilment disputes are handled.
- Whether payment is made at collection or online.

These states are a starting point for discussion, not a finalized backend contract.

## 4. Boundaries

The MVP use cases do not include delivery, table booking, full-menu ordering, loyalty programs, AI recommendations, dynamic pricing, or POS integration. These remain outside the initial scope unless validation justifies a change.
