# 01 — Agent rules · LeadQualify Bot

Save this file into the built repo root as `AGENTS.md` (and mirror it in `.cursor/rules/` if the tool uses it) during `12-scaffold.md`. It applies to every prompt in this folder. Long-form standards: `02-STANDARDS.md`.

## Product and stack
- **Product:** a WhatsApp sales-qualification pilot for one business and one campaign. A verified inbound WhatsApp conversation gets fixed questions, a deterministic rubric score, an operator-approved handoff notification, and a CSV/JSON export (`docs/product/PILOT_SPEC.md`).
- **Stack (from `docs/architecture/ADR.md`):** one Next.js full-stack app with server-side domain modules, a small provider worker, PostgreSQL (unique constraints for event IDs and idempotency keys). ORM, auth library, host and test tools are not fixed by the docs; `PLAN.md` records them. Look up the current stable/LTS release of every tool at scaffold time and pin it.
- **Not in the product:** no model/LLM API, no payments, no file uploads, no bulk outreach, no omnichannel inbox, no autonomous closing, no free-form AI qualification, no campaign sending.

## Doc map
| Need | Read |
|---|---|
| Features F1–F5, roles, states, open decisions LQ-01…LQ-09 | `docs/product/PILOT_SPEC.md` |
| Scope fence, milestones M1–M3 | `docs/product/SCOPE.md`, `docs/product/PRD.md` |
| Entities, modules, invariants | `docs/architecture/ARCHITECTURE.md`, `docs/architecture/ADR.md` |
| WhatsApp rules | `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md` |
| Case IDs `LQ-F1-P` … `LQ-F5-F` | `docs/engineering/TESTING_STRATEGY.md` |
| Env, deploy, backup, incidents | `docs/operations/DEPLOYMENT.md` |
| Handover deliverables | `docs/handover/HANDOVER.md` |
| Decisions, plan, progress | `ai-prompts/_state/SPEC-LOCK.md`, `PLAN.md`, `PROGRESS.md` |

`docs/` and `internal-files/` are the planning pack. Do not edit them. Report contradictions instead.

## Commands `[FILL AFTER 12-scaffold]`
Use only commands found in the repo's `package.json` and README. The docs propose `npm ci`, `npm test`, `npm run build`, `npm run start`, `npm run worker`, and `npx prisma migrate deploy` (only if the plan keeps Prisma). Record the real format, lint, typecheck, unit, integration, e2e, audit and secret-scan commands here once they exist.

## Domain vocabulary
Use: lead, conversation, campaign, question (set/version), answer, rubric (version), score, breakdown, qualified / unqualified, handoff, assignee, operator, worker, provider event, outbound job, export batch, audit entry, consent, opt-out. Lifecycle states exactly as the docs spell them: `received`, `qualifying`, `qualified_or_unqualified`, `handed_off`, `opted_out`, `handoff_failed`. Avoid `data`, `item`, `manager`, `helper`, `utils`.

## Style and voice
- Mirror the nearest existing code: same file, same module, then the golden example (`20-feature-F1.md` output), then framework idiom.
- Small functions, plain data. No class hierarchies, factories or DI frameworks unless the stack demands it. No abstraction for a single use; no interface with one implementation (the one planned exception is the provider sender port, see `30-integration-whatsapp.md`).
- Keep domain logic (state machine, scoring, answer validation, CSV escaping) in pure functions. Route handlers and worker loops stay thin.
- Handle errors only where something can fail and you can act. No blanket try/catch, no catch-and-ignore. Short specific messages.
- Avoid `any`, casts and non-null assertions unless commented with the reason. Use the type system for real constraints.

## Comments
Comment only the non-obvious why, for example `// LQ-F4: retry reuses the key so a timed-out accept cannot double-send`. No docstring on every function, no banners, no commented-out code, no TODO without an issue ID, no emojis, no mention of AI. Match the density of neighbouring files.

## Change discipline
- One concern per commit. Conventional Commits 1.0.0 (`02-STANDARDS.md §S8`). No drive-by refactors.
- No new dependency unless `PLAN.md` names it. Verify first (`§S2`): exact name exists, age, maintainer, licence, audit. Never invent an API; read the installed version's types.
- No secrets, real phone numbers, real lead answers or real provider payloads anywhere: code, fixtures, logs, commit messages. Synthetic data only; test phone numbers must be obviously fake and E.164-shaped.
- Protected files change only when the current prompt's *Produces* line says so: this file / `AGENTS.md` / `.cursor/rules/`, `.github/workflows/*`, Dockerfile/compose, package scripts (`postinstall`, `prepare`, `prebuild`), lockfiles (outside an approved dependency change), lint/format/tsconfig, `.env*`, applied migrations, existing tests (add only), `.gitignore`.

## Tests
- Names state behaviour and embed the case ID: `LQ-F4-F rejects handoff approval for an unqualified lead`.
- Arrange–act–assert, one idea per test, small fixture builders. Real PostgreSQL for integration tests. Fake only at boundaries: the WhatsApp HTTP API, clock, randomness/ID source.
- Never edit, skip, delete or weaken a test; never `skip`/`only`/`xfail`; never mock the unit under test. If a test looks wrong, stop and explain.

## Non-negotiables (from the docs)
1. The bot asks only saved questions and scores only the saved rubric. It sends no campaign.
2. Operator approval is required before any handoff notification. The worker cannot approve a handoff, edit the rubric or export.
3. No handoff is marked sent/notified without provider acceptance evidence. A failed send is visible and retryable. Never show false success.
4. Duplicate provider events and retries must not create a second lead, answer, handoff or message.
5. Every query and mutation is scoped by business ownership on the server. Lead, worker and anonymous access are denied by default.
6. Webhook signature is verified over the raw body before anything is parsed or stored. Persist before acknowledging.
7. Opt-out is honoured immediately and stops sends to that lead.
8. Question and rubric versions are stored with every answer, score and export.
9. Tokens, webhook secrets, session secrets and unapproved personal fields never reach the browser, logs, exports or fixtures.
10. No simulated provider success is ever acceptance evidence. If WhatsApp access is denied, stop; the written fallback (LQ-07) decides what happens.
11. Never claim the product is compliant, secure, provider-approved, delivered or accepted.

## Escalation
Stop and ask on: an open decision (LQ-xx or GAP-xx) with no approved assumption in `_state/SPEC-LOCK.md`, a doc contradiction, a need for a new dependency, any scope creep, missing credentials/sandbox, any step touching production or real personal data. After 3 failed focused attempts, stop and report.

## Verification report format
1. Files changed. 2. Exact commands run and results. 3. Case IDs now covered. 4. New dependencies (expect none). 5. Assumptions. 6. Open questions. 7. Human review focus: security-critical files, tests added/changed, protected files touched. Then one Conventional Commit message and a PR description (summary, case IDs, test plan, security/privacy impact, AI-assistance record: tool and model).
