# Handover — MenuQR Pro

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹27,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F5 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for QR menu, item/photo management, sold-out, static UPI and recommendation |
| Live/staging application | Not deployed | HTTPS URL, operator/public menu access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Photo storage and domain/QR | Not configured | Photo rights/access, stable slug, print asset and domain owner |
| Providers and credentials | Not configured | Client-owned hosting/storage/domain billing and rotated secrets; no POS/payment provider |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named restaurant owner signatory and approval date |

## Product-specific artifacts to verify

- One restaurant mobile QR menu with approved category/item/photo counts and file limits.
- Price/currency, availability/sold-out toggle and versioned publish without QR reprint.
- Stable QR slug/URL, print asset and client-owned domain evidence.
- Static merchant UPI ID/payee/instruction wording clearly labelled unverified; no order or paid state.
- One manually configured recommended/upsell block using a published item; unavailable item behavior is honest.
- Permission evidence: public/worker cannot edit menu/UPI/recommendation or access another restaurant.

## Open integration/compliance gates

- MQ-01: menu/category/item/photo count and file-size limits — Client owner + Studio lead — **Open — blocker**.
- MQ-02: price/currency, availability behavior and publish/version rules — Client owner — **Open — blocker**.
- MQ-03: QR slug/URL, print asset and domain ownership — Client owner — **Open — blocker**.
- MQ-04: merchant UPI ID/format, payee name and instruction wording — Client owner — **Open — blocker**.
- MQ-05: allergen/description text owner and approval — Client owner — **Open — blocker**.
- MQ-06: manual recommendation included; UPI is static/unverified — Studio lead + Client owner — **Resolved for this pilot, client sign-off required**.
- MQ-07: named acceptance signatory and representative menu/photo/UPI fixtures — Client owner — **Open — blocker**.
- MQ-08: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, menu/publish/UPI versions, licensed photos, QR print asset, synthetic fixtures and known limitations. Invite the client to its own hosting/storage/domain rather than emailing passwords. Rotate temporary secrets and remove developer access only after the client verifies menu, sold-out, UPI instructions, recommendation and restore. Confirm menu/photo/publish/UPI/recommendation export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F5 pass/fail records, fixture IDs, menu/publish versions, mobile/QR evidence, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed MenuQR Pro static-menu/static-UPI pilot for one restaurant**. Do not call it built, payment-verified or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed menu/customer data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm menu/photo/price/publish/QR/UPI/recommendation/content rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
