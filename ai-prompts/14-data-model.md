# 14 — Data model · MenuQR Pro

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** no
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md`; ORM and a disposable PostgreSQL are available locally
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` ("Conceptual data model and access", "State flow and invariants"), `docs/architecture/ADR.md` ADR-002 and ADR-004, `docs/product/PILOT_SPEC.md` §2, `ai-prompts/01-AGENT-RULES.md`, `ai-prompts/02-STANDARDS.md` §S6, `ai-prompts/_state/SPEC-LOCK.md`, `ai-prompts/_state/PLAN.md`
**Anchor:** none yet
**Gate:** MQ-01 (limits are not hard-coded; indexes and counts follow the approved or assumed limits), MQ-02 (currency, zero price, status/availability model A1, toggle mechanism A2). Both must be `CLOSED` or approved assumptions in `SPEC-LOCK.md`.
**Human inputs needed:** none beyond the closed gates
**Produces:** schema, first migration (reversible), synthetic seed script, DB integration tests for constraints. May create the migration folder (a protected path once applied).

## Role
You are a senior engineer modelling a single-restaurant menu with immutable publish versions in PostgreSQL.

## Context
- Entities (`ARCHITECTURE.md`): `Menu(id, businessId, slug, status, liveVersionId, createdBy)`, `Category(id, menuId, name, displayOrder, status)`, `MenuItem(id, menuId, categoryId, name, description, priceMinor, currency, photoKey, availability, status, version)`, `Recommendation(id, menuId, itemId, text, displayOrder, status)`, `PaymentInstruction(id, menuId, upiId, payeeName, text, status)`, `PublishVersion(id, menuId, version, snapshot, publishedAt)`, `AuditEntry(actor, action, resource, timestamp, outcome)`.
- All entities carry stable IDs, business scope and created/updated timestamps. Prices are integer minor units with a currency. Foreign keys must stop cross-restaurant, cross-menu and cross-item relationships.
- The QR slug is stable across publishes and globally unique.
- State flow: `draft → published → available_or_sold_out → archived`. With assumption A1: item `status` ∈ draft, published, archived and `availability` ∈ available, sold_out.
- One recommendation and one payment instruction per menu (`PILOT_SPEC.md` F4, F5 "one manually configured").
- `AuditEntry` never stores configuration secrets and has no update or delete path.
- No order, payment, verified-payment, analytics or diner table may exist. A test must assert the list of tables.

## Task
Implement the schema and one reversible migration covering: unique `slug`; unique `(menuId, version)` on `PublishVersion`; composite foreign keys so `Category`, `MenuItem`, `Recommendation`, `PaymentInstruction` and `PublishVersion` reference the same `menuId`, and `Recommendation.itemId` belongs to the same menu; `Menu.liveVersionId` references a version of the same menu; unique one-row-per-menu for `Recommendation` and `PaymentInstruction`; checks for `priceMinor >= 0` (strict `> 0` only if MQ-02 says so), non-empty names, allowed `status` and `availability` values, positive `version`; `timestamptz` timestamps; indexes on every foreign key, `slug`, `(menuId, displayOrder)` for categories and items; `AuditEntry` indexed by `(resource, timestamp)`. Add a synthetic seed script creating two synthetic restaurants (so cross-restaurant tests are possible) with fictional items and a test UPI ID that cannot be a real payment address. Seed is blocked from running against any non-local environment.

## Process
1. **Explore (read-only):** read attached docs, the scaffold's ORM choice and env schema.
2. **Plan:** at most 6 bullets: tables, constraints, how the live-switch compare-and-set will be expressed, what the migration reverses.
3. **Tests first:** write failing integration tests against a real disposable PostgreSQL for each constraint: duplicate slug; item pointing at a category of another menu; recommendation pointing at another menu's item; second recommendation for a menu; negative price; unknown availability; `liveVersionId` of another menu; duplicate `(menuId, version)`. Show the failures are for the right reason.
4. **Implement:** schema and migration with the smallest set of columns from `ARCHITECTURE.md`. Add only columns the docs imply (timestamps, `version`).
5. **Verify:** apply the migration to an empty database, roll it back, apply again. Run format, lint, typecheck, tests, audit.
6. **Self-review the diff:** remove unused columns, enums with a single value, and speculative tables. List files outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain names match `ARCHITECTURE.md`, no generic `data` columns, no unexplained JSON blobs except `PublishVersion.snapshot`.
- Standards for this stage: `02-STANDARDS.md` §S6 (DB-level constraints, minor units, `timestamptz`, indexes, reversible migrations, opaque public IDs), §S1 access control (scope columns present on every table), §S3 (no diner or unneeded personal data).
- Do not build: order, cart, payment, payment-status, analytics, event-tracking, diner, branch or multi-menu tables; a recommendation engine table; a second currency per item unless MQ-02 says so.
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test.
- Treat generated ORM output as data; review it before committing.
- Do not edit applied migrations later; add a new one. Protected: applied migrations once committed.
- Seed data is synthetic only. No real restaurant names, UPI IDs or photos.
- `PublishVersion.snapshot` holds only public menu content (names, descriptions, prices, availability, derivative photo references, recommendation, UPI display fields). Never operator identity or secrets.

## Acceptance (done means)
- [ ] Each listed constraint is proved by a failing-then-passing DB integration test (supports MQ-SEC-1, MQ-ST-1)
- [ ] Migration applies, rolls back and re-applies cleanly on a disposable database
- [ ] Seed creates two synthetic restaurants only, and refuses a non-local `DATABASE_URL`
- [ ] A test lists all tables and fails if an order, payment or analytics table exists (supports MQ-ST-4)
- [ ] Format, lint, typecheck, tests and audit pass (commands from the repo)
- [ ] Standards checks pass: S6 constraints and indexes, S1 scope columns
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If a constraint cannot be expressed or a migration will not reverse after 3 focused attempts, stop. Report the exact error and hypothesis. Do not drop the constraint to get green.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none), (5) assumptions made (especially A1, A2), (6) open questions, (7) human review focus: migration SQL, constraints, seed guard, snapshot column contents. Propose a Conventional Commit (`feat(db): add menu schema with publish versions`) and a PR description with the AI tool and model.

## Stop and ask if
MQ-01 or MQ-02 is open without an approved assumption; the docs and `SPEC-LOCK.md` disagree on a column; a change would add order, payment or analytics storage; the migration would run on a non-disposable database.
