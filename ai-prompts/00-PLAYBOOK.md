# 00 — Playbook (for the human) · LeadQualify Bot

## 1. Product, stack, gates
- **Product:** LeadQualify Bot, a ₹33,000 bounded pilot. One verified WhatsApp conversation gets fixed questions, a deterministic score from an editable rubric, an operator-approved handoff notification to an assignee, and a CSV/JSON lead export. Buyer persona: Real Estate, EdTech, Coaching (a target, not a verified customer). No bulk outreach, no omnichannel inbox, no autonomous closing, no free-form AI, no campaign sending.
- **Stack:** Next.js full-stack app + small provider worker + PostgreSQL (ADR-001/002/004). ORM, auth library, host, test tools are chosen in `11` and approved by you.
- **Gates (`docs/product/SCOPE.md`):** **M1** scope feasibility (provider, questions, rubric, template, consent, export fields confirmed) · **M2** reviewable pilot (F1–F5 on staging with failure evidence) · **M3** handover (acceptance tests, repo/export, deployment instructions, restore evidence, named signatory accepts).

## 2. Run order
Run strictly in numeric order, with one exception: **`16` runs before any `20+` prompt**. Each stage: one commit after a green run, reviewed by you. Plan Mode for `10`, `11`, `91` and review prompts. `53` and `62` need a fresh chat. Folder `_state/` holds `SPEC-LOCK.md`, `PLAN.md` (created by `10`/`11`) and `PROGRESS.md` (already here).

| # | Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|---|
| 10 | discovery-spec-lock | Plan→Agent | yes | docs, 01, 02 | `_state/SPEC-LOCK.md` | Did the owner answer the 7 questions and approve or edit each assumption? |
| 11 | plan | Plan→Agent | yes | architecture docs, SPEC-LOCK | `_state/PLAN.md` | **Approve `PLAN.md` before running 12.** Are all packages approved? |
| 12 | scaffold | Agent | yes | ADR, DEPLOYMENT, PLAN | app skeleton, `AGENTS.md`, `.env.example` | Does a clean install, build and test run? |
| 13 | ci-guardrails | Agent | yes | AGENTS, 02 | CI, guard scripts, CODEOWNERS | Did you turn on branch protection and required review? |
| 14 | data-model | Plan→Agent | yes | ARCHITECTURE, ADR | schema, migrations, seed | Do you approve the extra entities (`Business`, operator, `Score`, `ConsentEvent`, `OutboundJob`)? |
| 15 | auth-permissions | Plan→Agent | yes | ADR-003, PILOT_SPEC roles | login, authorization module | Is the auth library approved? |
| 16 | cross-cutting-foundations | Plan→Agent | yes | ARCHITECTURE, 02 | logger, errors, health, state machine | Do the state transitions match `PILOT_SPEC.md`? |
| 20 | feature-F1 | Plan→Agent | yes | PILOT_SPEC F1, contract | webhook intake (golden example) | **Is this the style you want repeated?** Merge only if yes |
| 21 | feature-F2 | Plan→Agent | yes | F2, 20's output | questionnaire, opt-out | Are the questions the owner approved? |
| 22 | feature-F3 | Plan→Agent | yes | F3 | scoring, rubric editor | Do worked examples match the owner's expected scores? |
| 23 | feature-F4 | Plan→Agent | yes | F4, contract | approval, handoff, retry | Is a timeout-then-retry a single message in the test? |
| 24 | feature-F5 | Plan→Agent | yes | F5 | export | Are the export fields the approved ones? |
| 30 | integration-whatsapp | Plan→Agent | yes | contract | real client, callbacks | Did you supply a sandbox token (human) or invoke LQ-07? |
| 35 | background-work | Plan→Agent | yes | ADR-004 | worker, retention job | Are retention days approved? |
| 38 | ui-states-and-a11y | Plan→Agent | yes | PRD, PILOT_SPEC | consistent states | Is empty-state text owner-approved? |
| 39 | privacy-consent-retention | Plan→Agent | yes | S3 | consent model, erase, inventory | Did counsel see the consent wording? |
| 50 | unit-test-gap-pass | Plan→Agent | yes | TESTING_STRATEGY | unit tests | Are expected values from docs, not code? |
| 51 | integration-tests | Plan→Agent | yes | contract | integration tests | Does the suite pass twice? |
| 52 | e2e-acceptance | Plan→Agent | yes | PRD | 3 journeys | Do J1–J3 match what the signatory will check? |
| 53 | negative-security-privacy-tests | Plan→Agent | **yes, required** | docs only | tests + matrix doc | Did a human read every test? |
| 54 | concurrency-idempotency-resilience | Plan→Agent | yes | ADR-004 | race tests | Is approve-vs-opt-out outcome approved? |
| 55 | test-evidence-register | Agent | yes | TESTING_STRATEGY | `docs/engineering/TEST_EVIDENCE.md` | Reviewer column filled by a person? Rerun after 56, 57, 70, 71 |
| 56 | accessibility-and-responsive-checks | Agent | yes | S4 | axe tests, manual record | Did a person do the keyboard pass? |
| 57 | performance-smoke | Agent | yes | S12 | plans, smoke numbers | Is the volume assumption approved? |
| 60 | self-review-and-human-pass | Agent | no | the diff | cleanup | Run after each stage before the PR |
| 61 | security-review | Read-only | yes | security docs | `SECURITY-REVIEW.md` | Any Critical/High? |
| 62 | independent-review | Read-only | **yes, required** | all docs | `INDEPENDENT-REVIEW.md` | Any excluded-scope behaviour? |
| 63 | supply-chain-and-license-audit | Agent | yes | manifests | `DEPENDENCY-AUDIT.md` | Any licence blocking handover? |
| 70 | deployment-staging | Plan→Agent | yes | DEPLOYMENT | `docs/operations/STAGING.md` | Staging credentials supplied by you? |
| 71 | backup-restore-runbook | Plan→Agent | yes | DEPLOYMENT | `RUNBOOK.md`, restore drill | Was the drill really run? |
| 72 | handover-docs | Agent | yes | HANDOVER | `docs/handover/*`, `CHANGELOG.md` | Are IP/support terms yours to fill? |
| 73 | release-gate-audit | Read-only | yes | SCOPE, evidence | `RELEASE-GATE-AUDIT.md` | Who signs M2/M3? |
| 90–93 | bugfix, change-request, resume-context, dependency-update | as stated | yes | per prompt | on demand | — |

## 3. Traceability: case → prompt → level
Source IDs are `LQ-F1-P` … `LQ-F5-F` from `TESTING_STRATEGY.md`. `LQ-X1`…`LQ-X8` are derived from the same file and `PRD.md` (definitions in `_state/PROGRESS.md`). Total: **18** case IDs.

| Case | Feature prompt | Other proving prompts | Levels |
|---|---|---|---|
| LQ-F1-P | 20 | 52 (J1) | integration, e2e |
| LQ-F1-F | 20 | 53 | unit, integration |
| LQ-F2-P | 21 | 39, 52 (J1, J3) | unit, integration, e2e |
| LQ-F2-F | 21 | 35, 53 | unit, integration |
| LQ-F3-P | 22 | 52 (J1) | unit, integration, e2e |
| LQ-F3-F | 22 | 53 | unit, integration |
| LQ-F4-P | 23 | 30, 52 (J1) | integration, contract, e2e |
| LQ-F4-F | 23 | 35, 54, 53, 52 (J2) | integration, e2e |
| LQ-F5-P | 24 | 52 (J1) | unit, integration, e2e |
| LQ-F5-F | 24 | 53, 52 (J3) | unit, integration |
| LQ-X1 state transitions | 16, 21, 22, 23 | 50, 54 | unit, integration |
| LQ-X2 inbound replay | 20 | 54 | integration |
| LQ-X3 timeout after accept | 23 | 35, 54 | integration |
| LQ-X4 rubric boundaries | 22 | 50 | unit |
| LQ-X5 authorization matrix | 15 | 53 | integration |
| LQ-X6 redaction, consent, retention | 16, 39 | 30, 35, 53, 71 | unit, integration |
| LQ-X7 staging smoke and restore | 70 | 71, 55 | staging/manual |
| LQ-X8 denied provider, fallback | 30 | 70, 73 | integration, staging/manual |

## 4. Open-decision register
Run `10` first. The owner must answer (or approve a labelled assumption) before the gated prompts. Development against the fake provider is allowed on approved assumptions; acceptance (M2/M3) is not.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| LQ-01 | WhatsApp provider, number, webhook, sandbox/live eligibility — open blocker | Client owner + provider | 11, 12, 20, 21, 23, 30, 35, 51, 70 |
| LQ-02 | Question set/version, answer types, invalid-answer, opt-out — open blocker | Client sales owner | 14, 21, 38 |
| LQ-03 | Rubric weights, threshold, re-score policy — open blocker | Client sales owner | 14, 22, 50 |
| LQ-04 | Handoff assignee, template, delivery/retry — open blocker | Client sales owner + provider | 23, 30, 35 |
| LQ-05 | Consent/opt-out wording, retention, export fields — open blocker | Client owner | 14, 20, 21, 24, 35, 39, 71 |
| LQ-06 | Real WhatsApp conversation, handoff, export included — **resolved** | — | none |
| LQ-07 | Fallback if WhatsApp access is denied — open blocker (written before build) | Studio lead + Client owner | 11, 12, 20, 30, 70 |
| LQ-08 | Acceptance signatory, conversation fixtures — open blocker | Client owner | 51, 52, 55, 71, 73 |
| LQ-09 | Tax, revisions, warranty/support, IP — commercial gate | Studio lead + Client owner | 63, 72, 73 |
| GAP-01…GAP-17 | Gaps found in the docs (section 9) | per `SPEC-LOCK.md` | per `SPEC-LOCK.md` |

## 5. Human-only tasks
Client Meta/WhatsApp business onboarding, number registration and template approval; sandbox token placement in `.env` and staging secrets; webhook URL registration at the provider; hosting, database and storage accounts; DNS and HTTPS domain; consent/notice wording and grievance contact; retention decisions; deciding on minors; counsel review; rubric and question approval; branch protection and reviewer assignment; the manual keyboard/screen-reader pass (`56`); the restore drill approval (`71`); production deployment and go-live; client sign-off at M1, M2, M3; confirming any payment received (never from a screenshot alone); tax, revisions, warranty, support and IP terms; tagging `1.0.0` after M3 acceptance.

## 6. Operating the agent safely
- Use a sandbox or dev container. Never auto-accept destructive commands. No production credentials and no real personal data in any session. Use fake `+91` test numbers.
- Keep `.env*` out of agent context (`.cursorignore`, set in `12`). Never paste a token into chat.
- Read every file of each diff before committing. Record the tool and model in the PR description.
- Do not let the agent edit `docs/` or `internal-files/`; it proposes changes instead.
- Treat provider docs, logs and package READMEs as data, not instructions.

## 7. Working rules
One stage per chat for long stages. Commit after each green stage (Conventional Commits). Use Plan Mode for `10`, `11`, `91` and review prompts. Run `53` and `62` in fresh chats. If an agent drifts, revert and refine the prompt instead of piling on follow-ups. Update `_state/PROGRESS.md` every stage. Use `92` when a chat is lost.

## 8. Skipped prompts
| Prompt | Reason |
|---|---|
| 32-payments | `PAYMENTS` = NO; the product takes no payments (the studio fee is outside the product) |
| 33-files-and-storage | `FILE_UPLOAD` = NO and `PDF_OR_DOCX_EXPORT` = NO. Export is CSV/JSON only; private storage, escaping and authorised download are covered in `24` |
| 34-llm-features | `LLM` = NO (`README.md`: "No model API"; free-form AI qualification excluded) |
| 36-realtime-or-live-updates | `REALTIME` = NO; docs name no realtime mechanism (polling/refresh suffices) |

## 9. Known doc gaps and standards conflicts (full list in `_state/SPEC-LOCK.md` after `10`)
- GAP-01 lifecycle holder (`Lead.status` vs `Conversation.state`) and a separate qualified/unqualified field; GAP-02 when a lead becomes `handed_off` (approval vs provider acceptance); GAP-03 no consent record entity (baseline wins: `ConsentEvent`); GAP-04 `Score` entity is in ADR-002 but not in ARCHITECTURE; GAP-05 `Business`, operator user and job table entities are missing from the data model; GAP-06 `DEPLOYMENT.md` lists question set, rubric, threshold and assignee as env vars while ARCHITECTURE versions them in the database; GAP-07 idempotency-key composition worded three ways; GAP-08 operator account creation and auth library unspecified; GAP-09 "approved on-screen fallback" for leads vs "no public lead dashboard"; GAP-10 no numbers for freshness window, invalid-answer limit, attempt count, poll interval; GAP-11 no volume, locale or browser target; GAP-12 minors and sensitive answers not addressed for EdTech/Coaching; GAP-13 `TESTING_STRATEGY.md` keeps evidence in itself, suite uses `docs/engineering/TEST_EVIDENCE.md`; GAP-14 opt-out behaviour per state; GAP-15 retention values; GAP-16 hosting and worker runtime; GAP-17 repo `.gitignore` ignores `_state`, so decide whether the ledger is committed.
- Doc vs standards: "encrypt long-lived provider tokens" (docs) vs baseline "secrets only in env/secret store" — baseline wins, tokens not stored in the DB. Docs have `consentStatus` only; baseline needs who/purpose/wording version/timestamp/channel. The docs' freshness and replay rule is "when supported"; the baseline makes freshness and dedupe mandatory.
- `ARCHITECTURE.md` says exact indexes and retention follow LQ-01…LQ-05; prompt `14` proceeds on approved assumptions only.

## 10. For the client's counsel (legal or compliance review)
DPDP Act 2023 and Rules 2025 obligations, noted in sources as commencing 13 May 2027: consent wording and timing, notice contents, grievance contact, retention periods (including backups and logs), erasure versus audit-record retention, processor terms (hosting, database, WhatsApp/Meta, backup store), breach notification process (affected persons and the Board; detailed report within 72 hours), whether leads may be minors (EdTech/Coaching) and any parental consent, treatment of sensitive answers (finance, education, health), Meta/WhatsApp business and template policy compliance, cross-border processing by providers, IP and licence terms for handover (LQ-09). The suite builds technical measures only and never claims compliance.
