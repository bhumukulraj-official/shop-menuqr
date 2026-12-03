# Testing and acceptance — MenuQR Pro

Status: **cases defined; execution not yet recorded**. Use approved synthetic menu items/photos and a test UPI ID. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| MQ-F1-P / MQ-F1-F | Mobile QR menu | **Pass:** the stable QR slug opens the published mobile menu with categories/items/prices/photos and current availability. | **Fail:** invalid slug, unpublished/draft items or load failure does not expose drafts; the prior published version remains available; diner cannot access configuration. |
| MQ-F2-P / MQ-F2-F | Manage categories/prices/photos | **Pass:** valid category/item/minor-unit price/photo saves within limits and publishes correctly. | **Fail:** invalid price, disallowed/oversize photo, over-limit items or failed upload preserves the draft and does not publish; diner/worker cannot edit; cross-restaurant access is denied. |
| MQ-F3-P / MQ-F3-F | Sold-out toggle | **Pass:** an operator toggles a published item and the public menu updates while the QR slug/URL stays unchanged. | **Fail:** invalid item/stale version/failed toggle leaves prior availability visible and shows retryable evidence; diner/worker cannot toggle; cross-restaurant access is denied. |
| MQ-F4-P / MQ-F4-F | UPI instructions | **Pass:** the approved merchant UPI ID/payee/instructions render as a static deep link with a clear “payment not verified” statement. | **Fail:** invalid UPI config is not published and the menu remains usable; no order/payment status is created; diner/worker cannot change config. |
| MQ-F5-P / MQ-F5-F | Recommended block | **Pass:** one manually selected published/available item renders in the approved order/text. | **Fail:** no selection hides the block; sold-out/unavailable selection follows the approved hide/warn rule; no recommendation engine is used; diner/worker cannot change selection. |

## State, publish and content checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including draft/publish versioning, availability toggle, archive and failed publish/toggle.
- Confirm the QR slug/URL and printed asset remain unchanged across price, photo, availability and recommendation edits.
- Test minor-unit price display, currency, long names/descriptions, photo limits and mobile layout; allergen text remains client-approved.
- Verify no order, payment, verified-payment or analytics record is created by viewing UPI instructions or recommendations.

## Security and operational checks

- Public sees only published content; drafts, configuration, operator identity and other restaurants are inaccessible; worker cannot change price/availability/UPI.
- Uploaded photos are type/size checked and originals are not publicly guessable; logs exclude operator secrets and unapproved content.
- Staging smoke, backup restore and one representative menu/publish/toggle/QR verification are recorded before M3.

## Release gate / evidence register

No unresolved critical/high security or data-loss defect is accepted. The business owner approves F1–F5, menu/photo/price/UPI/upsell policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Menu evidence | Published version, QR slug, item/price/availability and photo validation result |
| UPI/upsell evidence | Static UPI validation, no-payment-state check and recommendation visibility result |
| Handover | Accepted limitations, content/retention owner and client signatory |
