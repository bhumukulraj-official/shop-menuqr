# Product requirements — MenuQR Pro

Status: proposed for client confirmation. Budget envelope: ₹27,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business problem
Printing menus costly, no analytics. The original business claims are supplied assumptions, not independently validated market statistics.

## Users and intended result
- **Business owner/operator:** Restaurant / Cafe / Cloud Kitchen; approves settings, outputs and exceptions.
- **End user/data subject:** the customer, member, applicant, signer or other affected person where the workflow requires one. Exact permissions and consent are confirmed at kickoff; no public signup by default.

## Pilot functional requirements
1. **F1:** Show one restaurant mobile QR menu.
2. **F2:** Manage categories, item prices and photos.
3. **F3:** Toggle sold-out items without reprinting QR.
4. **F4:** Link to approved merchant UPI payment instructions, clearly labelled static and not payment-verified.
5. **F5:** Display one manually configured recommended/upsell block using a published menu item.

## Main user journey
The operator configures the approved inputs and provider sandbox → submits one eligible case → reviews the primary result → approves any external action → confirms the result/history. Human fallback remains available if an integration or model fails.

Domain lifecycle proposal: `draft → published → available_or_sold_out → archived`.

## Acceptance and success evidence
- Demonstrate F1–F5 using client-approved synthetic fixtures and retain sanitized evidence in the handover checklist.
- Validate one normal case, one invalid input, one permission failure and one provider failure before go-live. See TESTING_STRATEGY.md for feature-specific checks.
- No unsupported claims of accuracy, legal/tax compliance, saved costs, revenue uplift or production performance. Agree numeric targets using a real representative pilot dataset before acceptance.
- For asynchronous actions, show queued/failed/retry state rather than an incorrect success message. No silent data loss or duplicate external action on a retried input.

## Dependencies and launch constraints
- Static UPI link does not prove payment. No order or payment-verified state is created.
- Avoid collecting order data unless ordering is separately agreed.
- Allergen text is client-owned. The recommended block is manually configured, not a recommendation engine.
- The client supplies menu/photo limits, price/availability behavior, QR slug/URL, merchant UPI format, allergen text and upsell selection (`PILOT_SPEC.md` §3).

## Non-functional baseline
Use HTTPS, server-side secrets, least-privileged operator access, private original photos, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable public menu screens. Baseline workload is one business and the explicit limits above, not an unlimited multi-tenant SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build
See `PILOT_SPEC.md` §3. MQ-01 through MQ-05 and MQ-07 are unresolved build/acceptance blockers; MQ-08 is a commercial gate. MQ-06 records the resolved inclusion of one manual upsell block and the static-UPI wording at ₹27,000.
