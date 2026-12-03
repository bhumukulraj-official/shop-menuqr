# Architecture Decision Records — MenuQR Pro

These records cover the ₹27,000 bounded pilot for one restaurant, one QR menu and one manually configured recommendation.

## ADR-001 — Next.js full-stack application with static public menu

- **Status:** Accepted
- **Context:** The request mentioned upsells and UPI pay, but the approved pilot is a menu with availability and static payment instructions. Ordering, POS and payment verification are separate integrations.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a mobile public menu. Implement one manually configured recommended block and static merchant UPI instructions. Do not add ordering, POS, payment verification or a recommendation engine.
- **Consequences:** The pilot has no payment provider contract and no order data. The client must sign off the upsell/UPI wording (MQ-06). Ordering, automated reconciliation or personalized upsells require a new ADR and scope/price review.

## ADR-002 — PostgreSQL and private image storage for menu content

- **Status:** Accepted
- **Context:** Menu items, prices, availability and the QR slug must be editable without reprinting, while photos need controlled type/size and public delivery only for published items.
- **Decision:** Use PostgreSQL for `Menu`, `Category`, `MenuItem`, `Recommendation`, `PaymentInstruction`, `PublishVersion` and `AuditEntry`. Store prices as integer minor units with currency. Store uploaded photos in private/original storage with validated public derivatives for published items, or a private store with authorized public rendering. Keep the QR slug stable across publishes.
- **Consequences:** Availability/price changes are immediate without QR changes. The client must approve photo limits, retention and allergen content. Exact indexes/limits are set after MQ-01 to MQ-05 close.

## ADR-003 — Operator and public-diner authorization

- **Status:** Accepted
- **Context:** The menu is public, but management and configuration are private. There is no diner account or order journey.
- **Decision:** Use one maintained operator authentication mechanism with secure sessions and restaurant-scoped authorization. Public routes expose only the published menu, availability, recommendation and approved UPI instructions. Worker may render/optimize images but cannot change prices/availability or verify payment. No public order or payment-status endpoint exists.
- **Consequences:** No diner accounts or public admin are built. The client must own operator offboarding. Multi-branch menus or diner accounts need a new ADR and price.

## ADR-004 — Versioned publishing and static UPI/recommendation content

- **Status:** Accepted
- **Context:** A failed publish/toggle must not break the printed QR, and static UPI/recommendation content must not be mistaken for a transaction.
- **Decision:** Publish immutable menu versions and switch the live version atomically; keep the QR slug stable. Availability toggles are explicit version-checked mutations with audit. Validate UPI format and recommendation references before publishing, and hide unavailable recommendations under the approved rule. Treat UPI as a static deep link/instructions with no payment callback or verified state.
- **Consequences:** The public menu remains available during failed edits and the QR does not change. The operator reviews configuration warnings. Real payment verification, ordering or dynamic recommendations require new scope and provider contracts.
