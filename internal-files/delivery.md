# Delivery — MenuQR Pro

Nothing has been built, deployed, paid or accepted. Update this file when the work actually finishes, then mirror it into the studio seed.

Current description: proposed MenuQR Pro pilot for Restaurant / Cafe / Cloud Kitchen

## Delivery gates
| Gate | Evidence | Client approval | Status |
|---|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures | pending |
| M2 — reviewable pilot | Demonstrate F1–F5 and sold-out, static-UPI and recommended-block failure handling on staging | Owner reviews artifacts and requests in-scope corrections | pending |
| M3 — handover | Acceptance tests, repository/export, deployment instructions and backup/restore evidence | Named signatory records final acceptance | pending |

## Go / no-go
- Static UPI instructions do not prove payment; no payment-verified/order claim is allowed.
- The one recommended/upsell block is manually configured from published menu items.
- Avoid collecting order data unless ordering is separately agreed.
- Allergen text is client-owned.

## Fill in after completion
- Repository URL:
- Deployment URL:
- Acceptance signatory:
- Acceptance date:
- Payments received (amount, date, reference):
- Final delivery file or link:

## Seed files to add when this job is real
- `requests/shop-menuqr-req.json` — create, attach the brief, submit
- `quotes/shop-menuqr-quote.json` — create and send the quote from the line items above
- `projects/shop-menuqr-project.json` — only after the client accepts; the project is created by the quote-accepted event
- Record each installment when money is actually received. Leave milestones pending until that gate is approved.
