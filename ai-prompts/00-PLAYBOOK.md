# 00 — Playbook (for the human) · MenuQR Pro

Paths: `01-AGENT-RULES.md`, `02-STANDARDS.md`, the prompt files and `_state/` live in `ai-prompts/` at the repo root. Prompts name `docs/…` paths relative to the repo root.

## 1. Product, stack, gates
- **Product:** MenuQR Pro is a bounded ₹27,000 pilot for one restaurant, cafe or cloud kitchen: one mobile QR menu on a stable slug, sold-out toggle, one manual recommended block, and static UPI instructions that never prove payment. No ordering, no POS, no payment verification, no analytics.
- **Stack:** one Next.js full-stack app on Node.js, PostgreSQL, private photo storage with public derivatives (ADR-001, ADR-002). Language, ORM, auth library, test tools, hosting and photo storage are OPEN and fixed in `11-plan.md`.
- **Gates (`docs/product/SCOPE.md`):** M1 scope feasibility (F1 inputs, sample data, access, owner approves scope and fixtures). M2 reviewable pilot (F1–F5 plus sold-out, static-UPI and recommendation failure handling on staging). M3 handover (acceptance tests, repository, deployment instructions, restore evidence, named signatory accepts).

## 2. Run order
Run strictly in numeric order. **Exception: `16` runs before every `20+` prompt** (it is already before them numerically; do not start a feature without it). Plan Mode for `10`, `11`, `91` and the review prompts. One long stage per chat. Commit after every green stage.

| Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint for the human |
|---|---|---|---|---|---|
| 10-discovery-spec-lock | read-only | yes | all docs, 01, 02 | `_state/SPEC-LOCK.md` | Did the owner answer the 7 questions or approve each default? |
| 11-plan | plan | yes | docs, SPEC-LOCK | `_state/PLAN.md` | Approve libraries, slices, hosting. Write "PLAN APPROVED". |
| 12-scaffold | plan→agent | yes | ADR, DEPLOYMENT, PLAN | project, `AGENTS.md`, `.env.example` | Read lockfile, scripts, configs. Do fresh clone checks pass? |
| 13-ci-guardrails | agent | no | 01, 02 §S2 §S8 | CI, CODEOWNERS, PR template | Set branch protection and required reviewers yourself. |
| 14-data-model | plan→agent | no | ARCHITECTURE, ADR, SPEC-LOCK | schema, migration, seed | Read migration SQL and constraints. MQ-01, MQ-02 closed? |
| 15-auth-permissions | plan→agent | yes (tests) | ADR-003, PILOT_SPEC roles | auth, scope, admin script | Review the scope function and denial tests. |
| 16-cross-cutting-foundations | plan→agent | no | DEPLOYMENT, ARCHITECTURE | logger, envelope, health, headers, guards | Review redaction list and CSP. |
| 20-feature-F1-public-menu-and-publish | plan→agent | yes | PILOT_SPEC F1, ADR-004 | public menu, publish | **Golden example.** Approve its style before continuing. |
| 21-feature-F2-categories-items-prices | plan→agent | yes | PILOT_SPEC F2 | draft management | MQ-01, MQ-02, MQ-05 closed? |
| 22-feature-F3-sold-out-toggle | plan→agent | yes | PILOT_SPEC F3, ADR-004 | toggle | A2 and A7 approved? |
| 23-feature-F4-upi-instructions | plan→agent | yes | PILOT_SPEC F4 | UPI block | MQ-04, MQ-06 signed? Test UPI ID only. |
| 24-feature-F5-recommended-block | plan→agent | yes | PILOT_SPEC F5 | recommended block | A6 rule signed? |
| 33-files-and-storage | plan→agent | yes | ADR-002, DEPLOYMENT | photos, derivatives, QR asset | Storage target and image/QR libraries approved? |
| 35-background-work | plan→agent | no | PILOT_SPEC roles | service actor tests | A10 confirmed (no queue)? |
| 38-ui-states-and-a11y | plan→agent | no | PRD, PILOT_SPEC | states, forms, a11y | Walk the screens by keyboard. |
| 39-privacy-consent-retention | plan→agent | no | ARCHITECTURE, DEPLOYMENT | `docs/handover/DATA-INVENTORY.md`, erase | Send inventory and notice to the client's counsel. |
| 50-unit-test-gap-pass | agent | yes | TESTING_STRATEGY | unit tests | Check boundary values chosen. |
| 51-integration-tests | agent | yes | ARCHITECTURE | integration tests | Check the role matrix. |
| 52-e2e-acceptance | agent | yes | TESTING_STRATEGY | e2e journeys | Fixtures approved by client? |
| 53-negative-security-privacy-tests | agent | **yes, mandatory** | docs only | negative tests, notes | Review every expectation cell. |
| 54-concurrency-idempotency-resilience | agent | yes | ADR-004 | race tests | 20 stable runs? |
| 55-test-evidence-register | agent | yes | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Spot-check each PASS row. |
| 56-accessibility-and-responsive-checks | agent | yes | PRD, S4 | a11y tests, manual checklist | A human signs the manual pass. |
| 57-performance-smoke | agent | yes | S12 | plans, load, vitals | Misses recorded, not hidden? |
| 60-self-review-and-human-pass | agent | no | rules, diff | `_state/SELF-REVIEW.md` | You read every changed file. |
| 61-security-review | read-only | yes | ARCHITECTURE, S1 | `_state/SECURITY-REVIEW.md` | Triage critical and high. |
| 62-independent-review | read-only | **yes, mandatory** | docs, diff | `_state/REVIEW-62.md` | Triage blockers and majors. |
| 63-supply-chain-and-license-audit | agent | yes | manifests, S2 | `_state/SUPPLY-CHAIN.md` | Decide each flagged licence. |
| 70-deployment-staging | plan→agent | yes | DEPLOYMENT | staging, `docs/operations/STAGING.md` | You supply staging access and secrets. |
| 71-backup-restore-runbook | plan→agent | yes | DEPLOYMENT, DATA-INVENTORY | `docs/operations/RUNBOOK.md`, drill | Backup owner named? Counsel reviews breach steps. |
| 72-handover-docs | plan→agent | yes | HANDOVER, evidence | AS-BUILT, DEPENDENCIES, CHANGELOG | Read limitations and proposed doc edits. |
| 73-release-gate-audit | read-only | yes | SCOPE, evidence | `_state/GATE-AUDIT.md` | You decide gate acceptance and apply doc edits. |
| 90, 91, 92, 93 | utility | yes | as named | as named | Use when needed. |

Case-to-prompt links and statuses live in `_state/PROGRESS.md` and are repeated in section 3.

## 3. Traceability (case → owning prompts → level)
| Case | Prompts | Level |
|---|---|---|
| MQ-F1-P | 20, 52 | integration, e2e |
| MQ-F1-F | 20, 52, 53 | integration, e2e, negative |
| MQ-F2-P | 21, 33, 52 | unit, integration, e2e |
| MQ-F2-F | 21, 33, 53 | unit, integration, negative |
| MQ-F3-P | 22, 52 | integration, e2e |
| MQ-F3-F | 22, 53, 54 | unit, integration, negative |
| MQ-F4-P | 23, 52 | unit, integration, e2e |
| MQ-F4-F | 23, 53 | unit, integration, negative |
| MQ-F5-P | 24, 52 | unit, integration, e2e |
| MQ-F5-F | 24, 52, 53 | unit, integration, negative |
| MQ-ST-1 state transitions | 20, 21, 22, 50, 54 | unit, integration |
| MQ-ST-2 QR slug unchanged | 20, 22, 33, 51, 52 | integration, e2e |
| MQ-ST-3 price, text, photo limits, mobile layout | 20, 21, 33, 38, 50, 56 | unit, integration |
| MQ-ST-4 no order or payment records | 14, 23, 24, 51, 53 | integration, negative |
| MQ-SEC-1 scope and role denials | 15, 35, 51, 53 | integration, negative |
| MQ-SEC-2 upload and log safety | 16, 33, 53 | unit, integration, negative |
| MQ-OPS-1 staging smoke and restore | 55, 70, 71 | staging evidence |
| MQ-X-1 accessibility | 38, 56 | integration, manual |
| MQ-X-2 performance | 57 | measurement |
| MQ-X-3 concurrency and idempotency | 16, 22, 50, 54 | unit, integration |
| MQ-X-4 operator auth | 15, 53 | integration, negative |
| MQ-X-5 config, headers, health, logs | 12, 13, 16, 51, 70 | unit, integration, staging |
| MQ-X-6 privacy | 39, 71 | unit, integration, document |
| MQ-GATE-1 release gate | 55, 73 | audit |

MQ-F… IDs come from `docs/engineering/TESTING_STRATEGY.md`. MQ-ST, MQ-SEC and MQ-OPS label its unnumbered checks. MQ-X are baseline additions. 23 cases plus the gate.

## 4. Open decisions
`10` must run first. The owner answers before the gated prompts run.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| MQ-01 | menu, category, item, photo counts and file-size limits | client owner + studio lead | 11, 14, 20, 21, 33, 38, 50, 52, 57; M1 |
| MQ-02 | price and currency, availability, publish and version rules | client owner | 11, 14, 16, 20, 21, 22, 24, 38, 50, 54 |
| MQ-03 | QR slug, URL, print asset, domain ownership | client owner | 11, 16, 20, 33, 52, 70, 71 |
| MQ-04 | merchant UPI ID format, payee name, wording | client owner | 11, 23, 52 |
| MQ-05 | allergen and description text owner and approval | client owner | 11, 21, 23, 38, 56 |
| MQ-06 | one manual recommended block and static UPI (resolved; client sign-off needed) | studio lead + client owner | 23, 24 |
| MQ-07 | named acceptance signatory and fixtures | client owner | 33 (photo rights), 52, 55, 70, 73; M2, M3 |
| MQ-08 | tax, revisions, warranty, support, IP (commercial gate) | studio lead + client owner | 63, 72, 73 (reported, not decided); quote and contract |

Unlisted gaps resolved through assumptions A1–A13 in `10`: see section 9.

## 5. Human-only tasks
Client accounts for hosting, database, photo storage and domain; entering staging and production secrets; real UPI ID entry by the client; photo rights and licences; allergen text approval; DNS and printed QR sign-off; production deployment; branch protection and required reviewers; legal review; acceptance by the named signatory; payments and confirming receipt (never from a screenshot); removing developer access after client verification.

## 6. Operating the agent safely
- Run agents in a sandbox or dev container. No auto-accept for destructive commands. No `curl | sh`, no force-push.
- No production credentials and no real customer, menu or UPI data in any session. Synthetic data only.
- Keep `.env*` out of agent context with `.cursorignore` (done in `12`).
- Read every file in each diff before committing. Reviewers read the files, not the summary.
- Record the AI tool and model in the PR description.

## 7. Working rules
- One stage per chat for long stages. Commit after every green stage.
- Fresh chats for `53` and `62`. Use `92-resume-context.md` after any lost chat.
- If the agent drifts, revert and refine the prompt. Do not patch with follow-up chats.
- Protected files change only when a prompt lists them in Produces.
- Never edit existing tests to make them pass.

## 8. Skipped prompts
| Prompt | Reason |
|---|---|
| 30-integration-<provider> | No `INTEGRATION_CONTRACT*.md` and no outside provider (`docs/operations/DEPLOYMENT.md` "There is no live outside provider"). |
| 32-payments | PAYMENTS = NO. UPI is static instructions (ADR-001, ADR-004). |
| 34-llm-features | LLM = NO. The recommended block is manual. |
| 36-realtime-or-live-updates | REALTIME = NO. Freshness comes from cache invalidation (A7), not a live channel. |

Conditional prompts kept: 33 (FILE_UPLOAD YES, QR print asset), 35 (worker role exists, status OPEN), 38 (PUBLIC_UI), 39 (PERSONAL_DATA: operator account).

## 9. Doc gaps and standards conflicts
Doc gaps (each resolved by an assumption in `10`, needing owner approval):
- G1 `status` versus `availability` blur the state flow (A1).
- G2 Toggle is immediate but publish versions are immutable (A2).
- G3 Runbook says "unpublish" but no unpublish action exists (A3).
- G4 F5 mentions "link limits" with no link target (A6).
- G5 `DEPLOYMENT.md` lists slug, UPI and recommendation as env variables while F4 and F5 make them operator-edited (stored in the database).
- G6 No operator login method or account-creation path (A9).
- G7 Photo storage is `PHOTO_STORAGE_DIR` or `PHOTO_BUCKET`; host undecided.
- G8 "Worker/service" role without a defined process (A10).
- G9 PRD and testing doc mention provider failure and sandbox with no provider; read as storage, database and validation failures. M1 "provider sandbox success" is read as staging, database and storage access.
- G10 Status values for `Menu`, `Category`, `Recommendation`, `PaymentInstruction` undefined (A13).
- G11 `PRD.md` "Main user journey" and "End user/data subject" are template text (submit a case, approve an external action); ignored where they conflict with F1–F5.
- G12 `HANDOVER.md` names `TESTING_STRATEGY.md` as the evidence home; this suite writes a new `docs/engineering/TEST_EVIDENCE.md` and proposes a link, since agents may not edit existing docs.

Doc versus standards:
- Baseline adds what docs omit: login rate limit, CSRF, Argon2id, security headers, EXIF stripping, pixel-dimension cap, axe-core evidence, request IDs. Treated as additions (cases MQ-X-1, MQ-X-4, MQ-X-5).
- S3 retention: docs say retention is to be agreed; kept OPEN and gated, not guessed.
- S6 opaque public IDs versus the human-readable QR slug: the slug stays (docs require it); all other public IDs are opaque.
- S12 performance defaults used because docs state no targets; no SLA is claimed (`PRD.md`).
- Cross-restaurant 404 versus doc "denied": 404 proposed in A4.

## 10. For the client's counsel (not legal advice)
- Applicability and timing of India DPDP Act 2023 and DPDP Rules 2025 to the operator account data and hosting logs; operator notice text; grievance contact.
- Retention periods for menu, photos, publish versions, audit entries and backups; erase and offboarding.
- Breach-intimation steps in the runbook.
- Photo rights and licensing; allergen and ingredient disclosure responsibility for the restaurant; price display and tax wording.
- Wording of the static UPI block and any regulatory view on displaying payment instructions.
- IP, licence and warranty terms (MQ-08) and the licences of all dependencies at handover.
- Nothing here states that the product is compliant or secure.
