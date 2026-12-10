# Plately — MVP Use Cases

> Status: Draft for team review. Mermaid flowchart is used as a UML use-case-style overview.

## Actors and use cases

```mermaid
flowchart LR
    Customer([Customer])
    Staff([Business Staff])
    Admin([Administrator])
    subgraph Platform["Plately Platform"]
      UC1([Browse nearby offers])
      UC2([View offer and business details])
      UC3([Visit business and buy boxes])
      UC4([Present personal QR])
      UC5([View purchase activity and points])
      UB1([Manage business profile])
      UB2([Publish and manage Surprise Box offers])
      UB3([Set price, indicative quantity and availability])
      UB4([Mark offer sold out or unavailable])
      UB5([Scan customer QR and confirm purchase])
      UB6([View analytics and subscription])
      UA1([Moderate businesses and offers])
      UA2([Inspect attribution events])
    end
    Customer --- UC1
    Customer --- UC2
    Customer --- UC3
    Customer --- UC4
    Customer --- UC5
    Staff --- UB1
    Staff --- UB2
    Staff --- UB3
    Staff --- UB4
    Staff --- UB5
    Staff --- UB6
    Admin --- UA1
    Admin --- UA2
```

## Customer and business scenario

```mermaid
sequenceDiagram
    actor Customer
    participant App as Plately
    participant Business as Business / Staff
    Business->>App: Publish Surprise Box offer
    App-->>Customer: Display nearby offer
    Customer->>Business: Visit and request available boxes
    Business->>Business: Sell boxes and take payment directly
    opt Customer presents Plately QR
      Customer->>Business: Show personal QR
      Business->>App: Scan QR and confirm purchase quantity
      App->>App: Record attribution event and internal points
      App-->>Business: Confirmation
    end
    Business->>App: Update availability / mark sold out
```

## Offer lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Published
    Published --> Paused
    Paused --> Published
    Published --> SoldOut
    Published --> Completed
    Published --> Deactivated
    SoldOut --> [*]
    Completed --> [*]
    Deactivated --> [*]
```

The displayed quantity is informational. There is no reservation or real-time stock lock. The business controls actual stock.

## Boundaries
No reservations, online checkout, customer payments to Plately, delivery, full-menu ordering, or POS inventory synchronization. QR confirmation is an attribution mechanism, not independently verified POS evidence. Points may accrue internally; redeemable Rewards are deferred until funded.
