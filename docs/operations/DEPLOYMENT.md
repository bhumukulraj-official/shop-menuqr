# Deployment, integrations and operations — MenuQR Pro

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, database, photo storage, domain or production URL exists yet. Runtime: one Next.js full-stack application with a mobile public menu and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS, one PostgreSQL database, private/public menu-photo storage as approved and one client-owned domain/QR slug.
- Client owner supplies menu/category/item/photo count and file-size limits (MQ-01), price/currency/availability/publish/version rules (MQ-02), QR slug/URL/print asset/domain ownership (MQ-03), merchant UPI ID/format/payee name/instruction wording (MQ-04), allergen/description text owner/approval (MQ-05), representative menu/photo/UPI fixtures and acceptance signatory.
- No POS, ordering, payment-verification or recommendation-engine account is required. The client pays hosting/storage/domain fees directly.

## Provider-specific readiness

There is no live outside provider. Before activation, verify mobile menu rendering, photo limits, price/availability/publish versioning, stable QR slug/print asset and static UPI instructions with synthetic menu data. Confirm the UPI link is labelled static/unverified and no order or paid state is created. Any future POS, ordering or payment verification needs a new ADR, integration contract and scope/price decision.

## Environment separation

Use separate synthetic development, staging and production restaurants, databases, domains and photo prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `MENU_MAX_CATEGORIES`, `MENU_MAX_ITEMS`, `PHOTO_MAX_COUNT`, `PHOTO_MAX_BYTES`, `PHOTO_ALLOWED_TYPES` — approved menu/photo bounds.
- `MENU_CURRENCY`, `PRICE_MINOR_UNIT`, `PUBLISH_VERSION_RULE`, `SOLD_OUT_BEHAVIOR` — price/availability/publish behavior.
- `PUBLIC_MENU_SLUG`, `QR_PRINT_ASSET_PATH`, `PUBLIC_MENU_BASE_URL` — stable QR and print output.
- `UPI_MERCHANT_ID`, `UPI_PAYEE_NAME`, `UPI_INSTRUCTION_TEXT`, `UPI_VERIFICATION_MODE=static_unverified` — static instructions only.
- `RECOMMENDED_ITEM_ID`, `PHOTO_STORAGE_DIR` or `PHOTO_BUCKET`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — manual recommendation, storage and sanitized logging.

Never commit real menu/customer/payment data, UPI credentials/PIN, photos without rights, or session secrets. Use synthetic menu content until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and approved photo storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Run F1–F5 smoke and failure cases: invalid menu/photo/price, publish failure, sold-out toggle, invalid UPI format and unavailable recommended item.
4. Verify mobile menu/QR slug, category/item/photo/price display, sold-out toggle without QR reprint, versioned publish, static UPI wording and one manually configured recommendation. Confirm no order/payment-verified state, POS call or recommendation engine exists.
5. Deploy production only after client approval. Record version, migration, menu/publish/UPI versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client owner/technical contact owns database/photo backups, domain/QR recovery and menu/content retention. Proposed baseline until MQ-07 closes: daily encrypted PostgreSQL and photo backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Menu/photo/publish/UPI/recommendation retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe menu publish/photo errors, public menu availability, QR slug/domain health, invalid UPI configuration, storage growth, database health and backup age. Alert through one client-approved channel without customer/payment payloads or secrets. No external per-order/payment provider cost exists; hosting/storage/domain spend remains under the client-approved cap.

## Minimal incident runbook

- **Incorrect menu/price/UPI content:** unpublish the affected version, preserve publish/version evidence, obtain owner correction and verify the public QR page before republishing.
- **Photo/content exposure or rights issue:** remove affected public assets/access, preserve sanitized evidence and notify the owner under the approved response process.
- **Domain/QR failure:** restore the approved slug/domain mapping, verify the printed QR target and keep a rollback page; do not change the printed destination without owner approval.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
