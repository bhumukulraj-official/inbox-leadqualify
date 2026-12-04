# 14 — Data model and migrations · LeadQualify Bot

**Stage:** Start
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `12-scaffold.md`, `13-ci-guardrails.md`; migration tool installed; disposable test database runs
**Attach / @-reference:** `docs/architecture/ARCHITECTURE.md` (§"Conceptual data model and access", §"State flow and invariants"), `docs/architecture/ADR.md` (ADR-002, ADR-004), `docs/product/PILOT_SPEC.md` (§2 state rules), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S6), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** none yet
**Gate:** LQ-02 (question types/choices shape), LQ-03 (weights/threshold shape), LQ-05 (consent and retention fields), GAP-01 to GAP-07, GAP-14: closed or approved assumption
**Human inputs needed:** approval of any entity beyond the docs (`Business`, operator user, `Score`, `ConsentEvent`, `OutboundJob`)
**Produces:** schema, reversible migrations, synthetic seed script, DB test helpers. Protected files: migration files created here (new, unapplied elsewhere).

## Role
A senior backend engineer encoding a lead-qualification domain into PostgreSQL constraints.

## Context
- Entities (`ARCHITECTURE.md`): `Campaign`, `Question`, `RubricVersion`, `Lead`, `Conversation`, `Answer`, `Handoff`, `ProviderEvent`, `ExportBatch`, `AuditEntry`. ADR-002 adds `Score`. ADR-004 requires a job table. Baseline S3 adds a consent record. All carry stable IDs, `businessId`, created/updated timestamps.
- Unique: `ProviderEvent.providerEventId`; `Handoff.idempotencyKey`; `Answer(leadId, questionId, questionVersion)`.
- Foreign keys must prevent cross-campaign and cross-lead relations, for example an `Answer.questionId` must belong to the lead's campaign.
- Lifecycle values: `received`, `qualifying`, `qualified_or_unqualified`, `handed_off`, `opted_out`, `handoff_failed`; qualification outcome `qualified` or `unqualified` (per GAP-01).
- Question and rubric versions are stored with answers, scores and exports. `RubricVersion` rows are immutable once used.
- Concurrency: version column or transaction guard on `Lead` and `Handoff`.
- Store phone in E.164, timestamps `timestamptz` UTC. `ProviderEvent` stores a payload hash, not the payload.
- Retention (`LEAD_RETENTION_DAYS`) needs an expiry-friendly timestamp on `Lead`.

## Task
Create the schema and migrations for the entities above, with: check constraints on state and outcome values; unique constraints listed above; composite foreign keys that tie answers, scores, handoffs and conversations to the same campaign and business; indexes on every foreign key plus lead lookup by (`businessId`, `campaignId`, `status`), event-ID lookup, and due-job pick-up (`status`, `runAfter`); an `OutboundJob` table with `idempotencyKey` unique, `attempts`, `runAfter`, `lastError` (sanitised), `status`; an append-only `ConsentEvent` (lead, purpose, wording version, timestamp, channel, action granted/withdrawn); `AuditEntry` with actor, action, resource, timestamp, outcome; and a synthetic seed (one business, one campaign, one question set, one rubric, two fake leads on fake `+91` test-range numbers) that refuses to run when `NODE_ENV` is production. Migrations are reversible and backward-compatible. Add DB-level tests for each constraint.

## Process
1. **Explore (read-only):** read the attached docs and migration tooling config.
2. **Plan:** at most 6 bullets: table list, constraint list, seed, risks. Ask on any open gate.
3. **Tests first:** against a disposable PostgreSQL, write failing tests that attempt each violation: duplicate event ID, duplicate idempotency key, duplicate answer, cross-campaign answer, invalid state value, handoff on another business's lead. Show they fail for the right reason.
4. **Implement:** smallest schema that passes. Use the ORM's idiom from `PLAN.md`.
5. **Verify:** run migrate up, down, up; run all DB tests; format, lint, typecheck, audit.
6. **Self-review the diff:** remove unused columns; list every file outside *Produces*.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: domain vocabulary for table and column names; no generic `data` columns except a bounded sanitised error text.
- Standards: `§S6` (constraints in DB, index every FK, timestamptz UTC, E.164, opaque public IDs), `§S3` (consent record fields, retention timestamp), `§S1` (`businessId` on every entity).
- Do not build: tables for payments, uploads, users other than the operator, multi-business admin, message transcript storage beyond what the docs require, any column for age or guardian data (GAP-12).
- No new dependency unless `PLAN.md` names it.
- Never edit, skip, delete or loosen an existing test. Never edit a migration that has been applied elsewhere; add a new one.
- Seed data is synthetic. No real phone number, name or answer.
- Do not store provider tokens or webhook payload bodies in the database.

## Acceptance (done means)
- [ ] Each uniqueness/FK/check rule above has a failing-then-passing DB test, named after the rule (for example `LQ-F1-F rejects a second provider event with the same id`)
- [ ] Migrate up/down/up works on an empty database
- [ ] Seed runs in dev and refuses in production
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: `§S6` constraints, `§S3` consent table
- [ ] Diff contains only this stage's work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered (constraint tests tagged `LQ-F1-F`, `LQ-F4-F`, `LQ-X2`), (4) new dependencies (none expected), (5) assumptions, (6) open questions, (7) human review focus: migrations, constraints, indexes, seed guard. Propose `feat(db): add schema, constraints and seed` and a PR description.

## Stop and ask if
Question types or rubric shape (LQ-02/LQ-03) have no approved assumption; the owner has not approved the extra entities; a constraint would contradict `ARCHITECTURE.md`; any need to store a payload body or token.
