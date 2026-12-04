# PROGRESS — MenuQR Pro

Build agents update this file at the end of every prompt. Statuses for prompts: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED (<decision or reason>)`. Statuses for cases: `NOT RUN`, `PASS`, `FAIL`. A case is `PASS` only with a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

## Prompts

| Prompt | Stage | Status | Notes |
|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | |
| 11-plan | Start | NOT STARTED | |
| 12-scaffold | Start | NOT STARTED | |
| 13-ci-guardrails | Start | NOT STARTED | |
| 14-data-model | Start | NOT STARTED | |
| 15-auth-permissions | Start | NOT STARTED | |
| 16-cross-cutting-foundations | Start | NOT STARTED | runs before any 20+ prompt |
| 20-feature-F1-public-menu-and-publish | Build | NOT STARTED | golden example |
| 21-feature-F2-categories-items-prices | Build | NOT STARTED | photo parts close in 33 |
| 22-feature-F3-sold-out-toggle | Build | NOT STARTED | |
| 23-feature-F4-upi-instructions | Build | NOT STARTED | |
| 24-feature-F5-recommended-block | Build | NOT STARTED | |
| 33-files-and-storage | Build | NOT STARTED | photos and QR print asset |
| 35-background-work | Build | NOT STARTED | service role; expected no queue |
| 38-ui-states-and-a11y | Build | NOT STARTED | |
| 39-privacy-consent-retention | Build | NOT STARTED | |
| 50-unit-test-gap-pass | Test | NOT STARTED | |
| 51-integration-tests | Test | NOT STARTED | |
| 52-e2e-acceptance | Test | NOT STARTED | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | fresh chat |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | |
| 55-test-evidence-register | Test | NOT STARTED | |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | |
| 57-performance-smoke | Test | NOT STARTED | |
| 60-self-review-and-human-pass | Review | NOT STARTED | |
| 61-security-review | Review | NOT STARTED | |
| 62-independent-review | Review | NOT STARTED | fresh chat |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | |
| 70-deployment-staging | Ship | NOT STARTED | |
| 71-backup-restore-runbook | Ship | NOT STARTED | |
| 72-handover-docs | Ship | NOT STARTED | |
| 73-release-gate-audit | Ship | NOT STARTED | |
| 90-bugfix | Utility | NOT STARTED | as needed |
| 91-change-request | Utility | NOT STARTED | as needed |
| 92-resume-context | Utility | NOT STARTED | as needed |
| 93-dependency-update | Utility | NOT STARTED | as needed |

Skipped by design: 30 (no integration contracts), 32 (PAYMENTS = NO), 34 (LLM = NO), 36 (REALTIME = NO).

## Acceptance cases

Cases with an `MQ-F…` ID come from `docs/engineering/TESTING_STRATEGY.md`. `MQ-ST-…`, `MQ-SEC-…` and `MQ-OPS-1` are labels this suite gives to the unnumbered checks in that file. `MQ-X-…` are baseline additions from `02-STANDARDS.md`. `MQ-GATE-1` is the release gate.

| Case | What it proves | Owning prompts | Levels | Status |
|---|---|---|---|---|
| MQ-F1-P | stable slug opens the published mobile menu with categories, items, prices, photos, availability | 20, 52 | integration, e2e | NOT RUN |
| MQ-F1-F | invalid slug, draft items or load failure expose no drafts; prior version stays; diner cannot reach configuration | 20, 52, 53 | integration, e2e, negative | NOT RUN |
| MQ-F2-P | valid category, item, minor-unit price and photo save within limits and publish | 21, 33, 52 | unit, integration, e2e | NOT RUN |
| MQ-F2-F | invalid price, bad or oversize photo, over-limit items or failed upload preserve the draft; no publish; diner and worker cannot edit; cross-restaurant denied | 21, 33, 53 | unit, integration, negative | NOT RUN |
| MQ-F3-P | toggle on a published item updates the public menu; slug unchanged | 22, 52 | integration, e2e | NOT RUN |
| MQ-F3-F | invalid item, stale version or failed toggle keeps prior availability with retryable evidence; diner and worker cannot toggle; cross-restaurant denied | 22, 53, 54 | unit, integration, negative | NOT RUN |
| MQ-F4-P | approved UPI ID, payee and text render as a static link with "payment not verified" | 23, 52 | unit, integration, e2e | NOT RUN |
| MQ-F4-F | invalid UPI config not published; menu usable; no order or payment status; diner and worker cannot change config | 23, 53 | unit, integration, negative | NOT RUN |
| MQ-F5-P | one manually selected published available item renders in approved order and text | 24, 52 | unit, integration, e2e | NOT RUN |
| MQ-F5-F | no selection hides block; sold-out selection follows hide-and-warn rule; no engine; diner and worker cannot change | 24, 52, 53 | unit, integration, negative | NOT RUN |
| MQ-ST-1 | every transition in the state rules, including failed publish and toggle | 20, 21, 22, 50, 54 | unit, integration | NOT RUN |
| MQ-ST-2 | QR slug and URL unchanged across price, photo, availability and recommendation edits | 20, 22, 33, 51, 52 | integration, e2e | NOT RUN |
| MQ-ST-3 | minor-unit price display, currency, long text, photo limits, mobile layout; allergen text client-approved | 20, 21, 33, 38, 50, 56 | unit, integration | NOT RUN |
| MQ-ST-4 | viewing UPI or recommendation creates no order, payment, verified-payment or analytics record | 14, 23, 24, 51, 53 | integration, negative | NOT RUN |
| MQ-SEC-1 | public sees only published content; drafts, config, operator identity, other restaurants inaccessible; worker cannot change price, availability, UPI | 15, 35, 51, 53 | integration, negative | NOT RUN |
| MQ-SEC-2 | photos type and size checked; originals not guessable; logs exclude secrets and unapproved content | 16, 33, 53 | unit, integration, negative | NOT RUN |
| MQ-OPS-1 | staging smoke, restore drill, one representative menu, publish, toggle and QR verification recorded before M3 | 55, 70, 71 | staging evidence | NOT RUN |
| MQ-X-1 | accessibility: axe, keyboard-only, 320 px and 200% zoom | 38, 56 | integration, manual | NOT RUN |
| MQ-X-2 | performance: query plans, load smoke, LCP, INP, CLS | 57 | measurement | NOT RUN |
| MQ-X-3 | concurrency and idempotency: double publish, double toggle, replay, failure paths | 16, 22, 50, 54 | unit, integration | NOT RUN |
| MQ-X-4 | operator auth: login rate limit, cookie flags, rotation, logout, CSRF | 15, 53 | integration, negative | NOT RUN |
| MQ-X-5 | env schema, security headers, health endpoints, JSON logs | 12, 13, 16, 51, 70 | unit, integration, staging | NOT RUN |
| MQ-X-6 | privacy: data inventory, operator erase, no cookies or trackers, breach-answerable audit | 39, 71 | unit, integration, document | NOT RUN |
| MQ-GATE-1 | release gate: no open critical or high defect; owner approvals; evidence complete | 55, 73 | audit | NOT RUN |

## Decisions and deviations

(Empty. Build agents add one line per approved decision or deviation: date, prompt, decision, approver, ADR link if any.)
