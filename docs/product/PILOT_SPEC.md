# Pilot specification — MenuQR Pro

Status: **Proposed for client confirmation**. Price: **₹27,000**. Buyer: Restaurant / Cafe / Cloud Kitchen. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Printed menus are costly and cannot show availability or recommendations. The buyer is one restaurant/cafe/cloud-kitchen operator. The buyer pays the studio **₹27,000**; tax treatment is unconfirmed. The client pays hosting/domain and other fees directly.

### Current workflow and cost baseline

Today the restaurant prints menus, reprints or marks items when prices or availability change, and tells diners about recommendations verbally. Cost sits in menu printing, staff update time and outdated cards. Before M1, confirm menu items/update frequency, monthly reprint and staff minutes, current menu/print spend and QR/domain costs. No numeric printing saving, upsell revenue or order-value increase is claimed.

### Jobs to be done

1. Show one mobile QR menu with categories, item prices and photos.
2. Let the operator toggle sold-out items without reprinting the QR.
3. Show one manually configured recommended/upsell block.
4. Link to approved merchant UPI payment instructions without claiming payment verification.

### Client-showable outcome

A diner scans one QR, sees the current menu, sold-out states and a manually configured recommendation, then opens the merchant's approved UPI instructions. The operator updates items without reprinting. The app does not take orders, verify UPI payment or collect order data.

### Constraints and assumptions

- One restaurant, one menu, one QR slug/URL, one operator and one production environment. No POS integration, kitchen routing, automated payment reconciliation, delivery app or ordering.
- The request's “upsells” is satisfied by one manually configured recommended block; “UPI pay” is renamed to static UPI payment instructions and does not prove payment.
- The client supplies menu/photo limits, price/availability behavior, QR slug/URL, merchant UPI format, allergen text and upsell selection.
- Success means F1–F5 pass, sold-out and price changes appear without QR reprint, the upsell is manual and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Restaurant operator:** manages categories/items/photos/prices, sold-out toggles, the recommended block, UPI instructions and QR/publish settings.
- **Public diner:** views the published menu, sold-out states, recommendation and UPI instructions. Cannot edit or access drafts/analytics/configuration.
- **Worker/service:** renders/publishes the menu and optimizes approved images; cannot change prices/availability or verify payment.
- **Anonymous/public:** same as diner for the published menu only.

### F1 — Show one mobile QR menu

- **Actor:** Diner scans; operator publishes.
- **Input:** QR slug/URL and published menu version.
- **Output:** mobile-readable menu with categories/items/prices/photos and sold-out states.
- **Validation:** slug is unique/safe; only published items are shown; page is responsive and accessible.
- **Empty state:** no published items shows a truthful empty menu and no broken QR.
- **Error state:** publish/load failure leaves the prior published version available and shows a retryable operator error.
- **Permission failure:** diner cannot access drafts/configuration; cross-restaurant menu access is denied.

### F2 — Manage categories, prices and photos

- **Actor:** Operator.
- **Input:** category name/order, item name/description/price, photo and visibility.
- **Output:** saved draft menu with the approved item/photo limits.
- **Validation:** required names, price in minor units/currency, category order, photo type/size and item/photo count limits; allergen text is client-owned.
- **Empty state:** no categories/items shows a create action and no public empty sections.
- **Error state:** invalid price/photo or failed upload preserves the draft and shows field errors; the item is not published.
- **Permission failure:** diner/worker cannot edit; cross-restaurant item access is denied.

### F3 — Toggle sold-out without QR reprint

- **Actor:** Operator.
- **Input:** item ID and available/sold-out action.
- **Output:** updated availability on the published menu while the QR slug/URL remains unchanged.
- **Validation:** only an existing published item can be toggled; the action is version-checked and audited.
- **Empty state:** no items means no toggle action.
- **Error state:** failed toggle leaves the prior availability visible and shows a retryable error.
- **Permission failure:** diner/worker cannot toggle; cross-restaurant item access is denied.

### F4 — Link to approved merchant UPI instructions

- **Actor:** Operator configures; diner opens.
- **Input:** merchant UPI ID/format, payee name and approved instruction text.
- **Output:** static UPI deep link/instructions on the menu.
- **Validation:** UPI format and text are validated; the page states that payment is not verified and no order is created.
- **Empty state:** no approved UPI config hides the payment block and shows an operator warning.
- **Error state:** invalid UPI config is not published; the menu remains usable without payment instructions.
- **Permission failure:** diner/worker cannot change UPI config; cross-restaurant access is denied.

### F5 — Manually configured recommended/upsell block

- **Actor:** Operator configures; diner views.
- **Input:** one item/block selection, display text/order and visibility.
- **Output:** recommended block on the published menu.
- **Validation:** selected item must be published/available or the block is hidden; text/link limits apply; no recommendation engine or personalization is used.
- **Empty state:** no configured recommendation hides the block and does not fabricate an upsell.
- **Error state:** selected item becomes sold out/unavailable and the block hides or follows the approved display rule with an operator warning.
- **Permission failure:** diner/worker cannot change the recommendation; cross-restaurant item IDs are denied.

### State and action rules

`draft → published → available_or_sold_out → archived`

- Valid publish: `draft → published`; edits create a new draft and do not change the live menu until republished.
- Availability toggle: `published → available_or_sold_out`; the QR slug/URL is unchanged and the change is audited.
- Archive: `published|available_or_sold_out → archived`; the public menu no longer shows the item and the QR remains valid for the remaining menu.
- Failed publish/toggle preserves the prior live state and shows retryable evidence.
- UPI instructions and recommendations never create an order, payment or verified-payment state.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| MQ-01 | Menu/category/item/photo count and file-size limits | Client owner + Studio lead | **Open — blocker** | Blocks F1/F2 and M1 |
| MQ-02 | Price/currency, availability behavior and publish/version rules | Client owner | **Open — blocker** | Blocks F2/F3 |
| MQ-03 | QR slug/URL, print asset and domain ownership | Client owner | **Open — blocker** | Blocks F1 |
| MQ-04 | Merchant UPI ID/format, payee name and instruction wording | Client owner | **Open — blocker** | Blocks F4 |
| MQ-05 | Allergen/description text owner and approval | Client owner | **Open — blocker** | Blocks F2/F4 content acceptance |
| MQ-06 | One manually configured recommended/upsell block is included; UPI is static instructions, not verified payment | Studio lead + Client owner | **Resolved for this pilot, client sign-off required** | Added F5 and renamed F4 in PRD/SCOPE/request |
| MQ-07 | Named acceptance signatory and representative menu/photo/UPI fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| MQ-08 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved menu limits, pricing, QR, UPI, content and acceptance-owner items must be closed before a development prompt is treated as build-ready.
