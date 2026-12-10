# MVP Scope

> **Status:** Draft for team review  
> **Product stage:** Idea validation and MVP planning  
> **Initial market:** Ukraine  
> **Last updated:** 2026-12-10

## 1. Product definition
Plately is a local discovery and marketing platform for food businesses that want to attract customers to buy edible surplus through discounted **Surprise Boxes**.

A business publishes an offer. Plately displays its general description, price, location, indicative quantity, and availability window to nearby users. The customer visits the business and purchases boxes directly from staff, paying through the business's normal payment methods.

Plately does not take customer payment for the boxes, create reservations, guarantee stock at arrival, or manage delivery. It is not a conventional online ordering marketplace.

## 2. Value proposition

### Businesses
- Reach nearby people who may visit specifically to buy surplus.
- Recover some value from food that might otherwise be discarded.
- Attract new visitors who may become regular customers.
- Promote surplus without replacing the existing POS.
- See discovery and purchase-attribution statistics.

### Customers
- Discover discounted Surprise Boxes nearby.
- See business address, price, general contents/category, and availability window.
- Buy directly from the business, choosing any quantity currently available.
- Potentially accumulate Plately Points for confirmed purchases; redemption comes later.

### Core hypothesis
If Plately makes local surplus offers visible to nearby customers and gives businesses a simple way to publish and measure those offers, businesses will pay for customer reach and promotion.

## 3. User roles

### Customer
- Browse nearby offers and business details.
- Visit the business and buy directly from staff.
- Choose any quantity the business has available; Plately imposes no per-customer cap.
- Present a personal Plately QR at purchase for attribution.
- View purchase activity and, when enabled, points balance.
- Redeem points only after a separately launched Rewards programme.

### Business partner
- Manage a business profile.
- Create, edit, publish, pause, and close Surprise Box offers.
- Set description, price per box, indicative quantity, location, and availability window.
- Mark offers sold out/unavailable.
- Scan customer QR and confirm purchase and quantity.
- View attribution analytics and subscription details.

### Administrator
- Moderate accounts, businesses, and offers.
- Investigate reports and suspicious attribution events.
- Manage partner plans, promotions, and future rewards configuration.

## 4. Core journey
1. Business publishes a Surprise Box offer.
2. Plately displays it to users in the relevant area.
3. Customer discovers the offer and visits the business.
4. Customer buys the desired number of available boxes.
5. Customer pays the business directly.
6. Customer may show a personal QR; staff scans and confirms purchase and quantity.
7. Plately records a purchase-attribution event and may accrue internal points.
8. Business updates offer status when stock is sold out or the offer ends.

There is no in-app reservation, order, checkout, pickup token, or payment flow. Displayed quantity is informational and may change before arrival. The business controls actual stock and sale.

## 5. MVP scope

### Customer-facing
- Nearby discovery and offer browsing.
- Offer details: business, address, price per box, general contents/category, availability window, indicative quantity.
- Personal QR identity.
- Basic purchase activity history.
- Internal Plately Points ledger; no redemption in initial release.

### Business-facing
- Business registration/profile.
- Surprise Box offer creation, editing, publishing, pausing, and closure.
- Indicative quantity and availability-window management.
- Sold-out/unavailable status.
- QR scanning and purchase confirmation in Business Dashboard.
- Reported quantity confirmation.
- Basic analytics: views, interactions, QR-confirmed purchases, reported quantities.

### Operational
- Admin moderation.
- Audit trail for offer changes and purchase-attribution events.
- QR replay and duplicate-scan protection.
- Basic partner support.

## 6. Out of scope
- Reservations, carts, online checkout, or customer payments to Plately.
- Platform-managed refunds, payouts, or food-order fulfilment.
- Delivery or courier fleet.
- Full menus and conventional food ordering.
- Per-customer box limits imposed by Plately.
- Real-time stock synchronization or mandatory POS integration.
- AI demand prediction, expiry estimation, or dynamic pricing.
- Redeemable points, cash-equivalent rewards, or a platform-funded universal rewards pool.
- Advanced loyalty tiers, referral rewards, and cross-partner redemption.

## 7. Product rules

### Surprise Box
- Each offer represents a number of Surprise Boxes, not individually selectable dishes.
- Exact composition may vary with available surplus.
- Business must provide a clear general description and required allergen information; detailed disclosure rules remain to be validated.

### Availability and purchase
- No reservation or temporary stock allocation in Plately.
- Customer purchases directly from the business on arrival.
- Customer may buy any quantity the business is willing and able to sell.
- Displayed quantity is indicative, not guaranteed live inventory.
- Business is responsible for updating or closing sold-out offers.
- Interface must clearly state that availability is not guaranteed until purchase at the business.

### QR purchase attribution
- Customer QR identifies the Plately account; it is not a payment instrument or proof of payment.
- Staff scans the QR and explicitly confirms the on-site purchase and quantity in Business Dashboard.
- Server records an auditable event and prevents duplicate processing.
- Event is staff-confirmed attribution, not independently verified POS accounting.
- QR workflow should be quick and must not block an ordinary sale if customer does not participate.

### Business model
- Initial revenue direction: monthly business subscription plus optional paid promotion.
- Customer pays business directly; Plately does not collect box-sale amounts.
- No per-box commission initially because complete sales data is unavailable without POS integration.
- Subscription tiers, prices, trial, promotion pricing, and billing provider remain undecided.

### Points and future Rewards
- Confirmed purchase events may accrue internal points from the beginning, even while the balance/UI is hidden.
- Points are not money, have no guaranteed cash value, and cannot be redeemed in the MVP.
- Keep an auditable points ledger; corrections use compensating entries.
- Future Rewards may offer partner-funded benefits or other funded rewards.
- Do not promise redemption, conversion rate, expiry, or monetary value before funding and rules are published.
- Initial MVP must not create an unfunded financial liability for Plately.

## 8. Quality and security requirements
- QR identifiers must be unguessable and not expose internal user IDs.
- Protect QR scanning and purchase confirmation with business-member authorization.
- Prevent duplicate scans and duplicate point accrual.
- Audit who confirmed a purchase, when, for which business, and reported quantity.
- Do not treat reported quantity as verified POS inventory.
- Restrict business users to their own offers and analytics.
- Minimize personal data and make non-reservation/availability disclaimers clear.

## 9. Success metrics

### Supply and business adoption
- Businesses onboarded and publishing.
- Offers per business over time.
- Repeat publication and partner retention.
- Subscription conversion and churn once paid plans launch.

### Discovery and demand
- Offer impressions and detail views.
- Click-throughs to business details/directions.
- QR-confirmed visits/purchases.
- Reported boxes sold in confirmed events.
- Repeat customer visit rate.

### Platform effectiveness
- View-to-QR-confirmed-purchase conversion.
- Customer/business acquisition cost.
- Revenue per business and subscription retention.
- Share of businesses reporting measurable value.

QR-confirmed events are attribution signals, not complete sales accounting. Metrics must distinguish staff-confirmed Plately purchases from total business sales.

## 10. Open decisions
1. Pilot city and business categories.
2. Required contents, ingredients, and allergen disclosures.
3. Subscription tiers, prices, trial, and billing terms.
4. Paid promotion formats and pricing.
5. QR scan/confirmation UX and staff permissions.
6. Whether QR requires an account; anonymous browsing policy.
7. Anti-abuse and purchase-event correction policy.
8. Points accrual rate and accounting policy; redemption remains deferred.
9. Authentication, notifications, privacy, and retention.

## 11. Implementation order
1. Offer publication and discovery.
2. Business accounts and offer management.
3. Customer identity and personal QR.
4. Business Dashboard QR scanning and purchase confirmation.
5. Event ledger, duplicate protection, and basic analytics.
6. Subscription/billing after commercial terms are defined.
7. Pilot and validate willingness to pay.
8. Funded Rewards redemption only after economics and partner funding are established.

## 12. Scope principle
Build the smallest reliable flow from publication to customer discovery and on-site purchase, while giving businesses credible evidence of reach and purchases attributed to Plately. Do not build online ordering, reservations, food payments, inventory control, or an unfunded rewards liability unless pilot evidence justifies a change.
