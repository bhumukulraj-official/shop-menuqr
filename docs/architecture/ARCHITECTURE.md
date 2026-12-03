# Architecture — MenuQR Pro

Status: proposed minimal design for the ₹27,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with a mobile public menu.** Modules: operator identity/menu management → category/item/photo/price → versioned publish → stable QR slug → availability toggle → manual recommendation → static UPI instructions → audit/error handling. Every mutation passes server-side validation and restaurant-scope authorization. No ordering, POS, payment verification or recommendation engine exists.

Data flow: draft menu → validated publish version → atomic live switch → public QR menu → availability/recommendation/UPI rendering. Publish/toggle are synchronous and version-checked; image processing is bounded. A failed publish/toggle preserves the prior live menu and shows retryable evidence.

## Conceptual data model and access

- `Menu(id,businessId,slug,status,liveVersionId,createdBy)` — Operator read/write/publish; Public read live published only; Worker read.
- `Category(id,menuId,name,displayOrder,status)` — Operator read/write; Public read published; Worker read.
- `MenuItem(id,menuId,categoryId,name,description,priceMinor,currency,photoKey,availability,status,version)` — Operator read/write/toggle; Public read published; Worker read/render.
- `Recommendation(id,menuId,itemId,text,displayOrder,status)` — Operator read/write; Public read published valid; Worker read.
- `PaymentInstruction(id,menuId,upiId,payeeName,text,status)` — Operator read/write; Public read published approved; Worker read.
- `PublishVersion(id,menuId,version,snapshot,publishedAt)` — Operator read/create; Public read live; Worker create/render.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact configuration secrets.

All entities carry stable IDs, business scope and created/updated timestamps. Prices are integer minor units with currency. Foreign keys prevent cross-restaurant/menu/item relationships. The QR slug is stable across publishes. Exact indexes/limits are implemented after MQ-01 to MQ-05 close.

## State flow and invariants

`draft → published → available_or_sold_out → archived`

- Valid publish: `draft → published`; edits create a new draft and leave the live menu unchanged until republished.
- Availability toggle: `published → available_or_sold_out`; the QR slug/URL is unchanged and the change is audited.
- Archive: `published|available_or_sold_out → archived`; the public menu no longer shows the item and the QR remains valid for the remaining menu.
- Failed publish/toggle preserves the prior live state and shows retryable evidence.
- UPI instructions and recommendations never create an order, payment or verified-payment state.

Reject actions that do not apply to the current state and use version guards on publish/toggle mutations. A failed publish/toggle preserves retryable state and visible evidence. No public view changes menu or payment state.

## Security and privacy model

- Single-restaurant scope. Every menu, category, item, recommendation and payment-instruction query checks business ownership; public routes expose only the live published menu.
- Use one maintained operator auth mechanism with secure sessions. Worker may render/optimize images but cannot change prices/availability or verify payment. Diners have no account or edit access.
- Validate slug, category/item names, minor-unit prices, photo type/size and UPI format; sanitize rendered text and parameterize database access.
- Store original photos privately with validated public derivatives for published items, or an equivalent authorized public rendering. Do not expose originals by guessable URL.
- Record audit entries for publish, price/availability, recommendation/UPI configuration and denied attempts. No order or payment data is collected.
- Use synthetic menu content until production approval. Agree retention/backup and content ownership before launch.

## Product-specific safety / design decisions

- The QR slug/URL never changes when menu content or availability changes.
- UPI is static instructions/deep link and does not prove payment; no order is created.
- The recommended block is manually configured; no recommendation engine or personalization is used.
- Allergen text is client-owned and approved.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
