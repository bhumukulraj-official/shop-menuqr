# Cost — MenuQR Pro

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹27,000
- Total in paise for payment APIs: 2700000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,400 | 540000 |
| Implement the approved pilot workflow | ₹14,850 | 1485000 |
| Acceptance tests and defect corrections | ₹4,050 | 405000 |
| Deployment instructions and handover | ₹2,700 | 270000 |
| **Total** | **₹27,000** | **2700000** |

## Payment schedule
- Advance, on accepted quote: ₹13,500 (1350000 paise)
- Final, on the agreed review gate: ₹13,500 (1350000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
POS integration, kitchen routing, automated payment reconciliation, delivery app. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| MQ-01 menu/category/item/photo count and file-size limits | Client owner + Studio lead | Open — blocker | M1; blocks menu/photos |
| MQ-02 price/currency/availability/publish/version rules | Client owner | Open — blocker | M1; blocks menu/sold-out |
| MQ-03 QR slug/URL/print asset/domain ownership | Client owner | Open — blocker | M1; blocks QR menu |
| MQ-04 merchant UPI ID/format/payee/instruction wording | Client owner | Open — blocker | M1; blocks UPI instructions |
| MQ-05 allergen/description text owner and approval | Client owner | Open — blocker | M1/M2; blocks content acceptance |
| MQ-07 acceptance signatory and menu/photo/UPI fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| MQ-06 one manually configured recommended/upsell block included; UPI is static instructions, not verified payment | Studio lead + Client owner | Resolved for this pilot, client sign-off required | Added F5 and renamed F4 in PRD/SCOPE/request |
| MQ-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
