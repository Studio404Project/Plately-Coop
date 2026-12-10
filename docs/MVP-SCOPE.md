# MVP Scope

> **Status:** Draft for team review  
> **Product stage:** Idea validation and MVP planning  
> **Initial market:** Ukraine  
> **Last updated:** 2026-12-10

## 1. Product definition

Plately is a platform that helps restaurants and other food businesses sell edible surplus food at a reduced price instead of discarding it.

Customers discover nearby offers, reserve available Surprise Boxes in the app, then collect their reservations directly from the business during a defined pickup window.

Plately is not a food-delivery service, courier fleet, table-booking platform, or full restaurant ordering marketplace. The initial product focuses on connecting surplus food supply with nearby customers and making reservation, payment, and pickup reliable.

## 2. Problem and value proposition

### For food businesses

- Recover part of the value of food that might otherwise go unsold.
- Reach nearby customers who are willing to purchase discounted surplus food.
- Offer surplus without managing delivery or building a separate sales channel.
- Learn whether publishing surplus offers can become a repeatable operational process.

### For customers

- Find discounted food nearby.
- See the essential conditions before committing: price, number of boxes, a general description and relevant allergen information, and pickup time.
- Reserve available boxes through the app.
- Collect the order directly from the business.

### Core product hypothesis

If businesses can publish surplus offers quickly and customers can reserve, pay for, and collect them with minimal friction, both sides will have a reason to use Plately repeatedly.

This hypothesis must be validated through restaurant interviews, customer research, and a small pilot. The MVP itself is not proof of product-market fit.

## 3. User roles

### Customer

A customer can:

- Create and manage an account.
- Browse available offers.
- View offer details and pickup conditions.
- Reserve an available quantity.
- Pay for a reservation.
- Receive an order confirmation and a pickup code or QR token.
- Present the token at collection.
- Review an order after it has been completed.

### Business partner

A business partner can:

- Create and manage a business account/profile.
- Create, edit, publish, and deactivate offers.
- Set an offer description, price, available quantity, and pickup window.
- View reservations and their payment/pickup statuses.
- Verify a customer's pickup token and mark an order as collected.

### Administrator

An administrator needs a minimal operational interface to:

- Review and disable accounts or offers when necessary.
- Inspect orders and their state transitions.
- Help resolve basic support cases.
- Access enough information to investigate failed or disputed fulfilment.

The exact scope of administration can remain small during the pilot.

## 4. Core customer and partner journey

1. A business partner creates an offer for available surplus food.
2. The offer becomes visible to customers in the relevant area.
3. A customer opens the offer and checks its description, price, quantity, and pickup window.
4. The customer selects a quantity and makes a reservation.
5. Plately immediately deducts the reserved quantity from the offer's available stock and confirms the reservation.
6. The customer visits the business during the pickup window.
7. The business verifies the reservation (for example, using a pickup code or QR token) and marks it as collected.
8. The customer can leave feedback after successful fulfilment.

Reservation creation immediately claims the selected quantity. There is no temporary stock hold, payment countdown, or automatic expiry. Cancellation and no-show handling must be specified before implementation.

## 5. MVP feature scope

The initial MVP should contain only the capabilities required to complete the core journey reliably.

### Customer-facing

- Registration, login, and basic account management.
- Discovery of nearby available offers.
- Offer details, including price, quantity, and pickup window.
- Reservation of available quantity.
- Reservation confirmation and pickup code/QR token.
- Order status and basic order history.
- Review or rating after a completed order.

### Business-facing

- Business registration/profile.
- Offer creation, editing, publishing, and deactivation.
- Offer quantity and pickup-window management.
- Reservation list and order status visibility.
- Pickup-token verification and collection confirmation.

### Operational

- Basic administrator access.
- Basic account and offer moderation.
- Order inspection for support and dispute handling.
- Clear status transitions and failure messages.

## 6. Explicitly out of scope for the first MVP

The following ideas may be revisited after validation, but they are not required to test the core product hypothesis:

- Delivery, couriers, or a delivery fleet.
- A full restaurant menu and conventional food-ordering marketplace.
- Table reservations.
- Replacing a restaurant's POS or inventory system.
- AI-based demand prediction or expiry estimation.
- Dynamic pricing recommendations.
- POS integrations, including Poster integration.
- Personalized recommendations.
- Loyalty programs, subscriptions, or referral systems.
- Paid promoted placements and advertising.
- Advanced business analytics.
- Expansion into non-food surplus categories.

## 7. Product rules that require validation

These decisions affect the product, business model, and technical design. They should not be silently assumed.

### Offer format

- **Initial format: Surprise Boxes.** Each offer represents a number of boxes with a broadly described category or expected contents, not a menu of individually selectable dishes. The exact combination may vary with the surplus available.
- What minimum information must a business provide about the box, ingredients, allergens, dietary suitability, and possible substitutions?
- How should the interface explain that the exact contents are not guaranteed, while still giving customers enough information to make an informed choice?

### Availability and reservations

- A successful reservation immediately makes the selected quantity unavailable to other customers.
- There is no temporary stock hold, payment countdown, or automatic reservation expiry.
- Can a customer reserve more than one unit of the same offer?
- Under what conditions can a reservation be cancelled and its quantity returned to availability?
- What is the operational process for no-shows?

### Pickup and fulfilment

- How long is the pickup window?
- What happens when a customer arrives late or does not arrive?
- What happens if a business closes unexpectedly or cannot provide the paid order?
- Can a business cancel an offer or reservation after payment?

### Payments and commercial terms

- Is payment made at the business during collection or in the app?
- Which payment methods are suitable for the pilot market?
- Who pays the platform commission: the business, the customer, or both?
- How is commission calculated, and how are payment-provider fees handled?
- How and when are funds transferred to business partners?
- If online payment is introduced, what are the refund rules for cancellations, failed fulfilment, and other exceptional cases?

No commission rate, offer price, partner fee, or payout schedule is fixed by this document. These require market validation and unit-economics analysis.

### Trust and moderation

- What minimum information must be shown about food contents and allergens?
- How are ratings and reviews moderated?
- What evidence is needed to resolve a disputed or incorrectly fulfilled order?
- What checks are required before a business can publish offers?

### Pilot

- Which city or geographic area should be used for the first pilot?
- Which types of food businesses should be approached first?
- What minimum number of active partners and offers is needed to learn from the pilot?

## 8. Reliability, security, and quality requirements

The MVP must protect the core transaction even if its interface is simple.

- Prevent two customers from purchasing the same remaining unit.
- Ensure each pickup token is unique, tied to the correct order, and usable only once.
- Restrict business users to their own offers and orders.
- Keep order and payment states consistent and auditable.
- Provide clear outcomes for failed payments, expired reservations, cancellations, and failed pickup.
- Collect only the personal data needed to operate the service.
- Avoid exposing customer or business information to unauthorized users.

## 9. MVP success metrics

The pilot should measure behaviour and operational reliability rather than vanity metrics alone.

### Supply

- Number of businesses onboarded.
- Number of businesses publishing offers.
- Number of offers published per business over time.
- Share of partners that publish again after their first offer.

### Demand and conversion

- Number of available offers and units.
- Units reserved and sold.
- Offer-view-to-reservation conversion.
- Reservation-to-successful-payment conversion.
- Repeat purchase rate.

### Fulfilment and quality

- Share of paid orders successfully collected.
- Cancellation, refund, no-show, and failed-fulfilment rates.
- Customer and partner feedback.
- Support cases and their causes.

Numerical targets should be set after the pilot geography, partner segment, and baseline assumptions are defined.

## 10. Dependencies and open decisions

The following decisions should be resolved before the MVP implementation is considered fully specified:

1. Initial pilot city and business categories.
2. Required Surprise Box description, ingredients, allergen and dietary information.
3. Cancellation, no-show, late pickup, and failed-fulfilment policies.
4. Payment method and any required refund/payout flow.
5. Partner onboarding and pickup verification process.
6. Commission model and basic unit economics.
7. Minimum administration and customer-support workflow.

## 11. Suggested implementation order

1. Finalize the customer, business, and exception flows.
2. Define the order state machine and reservation lifecycle.
3. Define the initial data model and API boundaries.
4. Implement authentication and business profiles.
5. Implement offer management and availability.
6. Implement discovery and reservation with stock protection.
7. Integrate payment and payment confirmation.
8. Implement pickup-token verification and order completion.
9. Add basic reviews, administration, and support visibility.
10. Test end-to-end flows with pilot partners before public release.

## 12. Scope principle

Build the smallest reliable flow that takes a real surplus-food offer from publication to paid customer pickup.

Anything that does not help validate that flow should remain outside the first MVP until research or pilot evidence justifies adding it.
