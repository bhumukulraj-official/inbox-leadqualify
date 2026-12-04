# 35 — Background work: provider worker and retention job · LeadQualify Bot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `30-integration-whatsapp.md`; real sender exists behind the port
**Attach / @-reference:** `docs/architecture/ADR.md` (ADR-001, ADR-004), `docs/architecture/ARCHITECTURE.md`, `docs/operations/DEPLOYMENT.md` (§"Proposed commands", §"Monitoring and cost control", §"Minimal incident runbook"), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3 Retention, §S5, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 output (`20-feature-F1.md`) for style; the job rows from F2/F4
**Gate:** GAP-10 (`PROVIDER_MAX_ATTEMPTS`, poll interval, backoff parameters), GAP-15 and LQ-05 (`LEAD_RETENTION_DAYS`), GAP-16 (worker runtime on the approved host), LQ-04 (retry semantics): closed or approved assumption in `_state/SPEC-LOCK.md`
**Human inputs needed:** the approved retention days and the retention action (delete or anonymise) from the owner
**Produces:** worker entry (`npm run worker` as set in `12`), job claiming, retry/backoff, permanent-failure handling, retention job, graceful shutdown, old-job and failure metrics, tests. Protected files: none.

## Role
A senior engineer implementing a small PostgreSQL-backed job worker with safe retries.

## Context
- ADR-004: outbound questions and handoff notifications go through a small PostgreSQL-backed job table with bounded exponential backoff; the operator reviews permanent failures; scoring and export stay synchronous. ADR-001: the worker lives in the same codebase.
- Jobs already carry an idempotency key and status (`14`). The sender port returns `accepted`, permanent failure, transient failure or `unknown-outcome` (`30`).
- Retry reuses the same event and message keys (`INTEGRATION_CONTRACT_WHATSAPP.md`). Permanent failures stop for operator review. Provider outage leaves visible queued or failed work, never false success.
- Monitoring signals named in `DEPLOYMENT.md`: webhook/auth failures, handoff send failures and old jobs, export failures, backup age. Pause sends on repeated permanent failure or budget exhaustion.
- Incident runbook: WhatsApp outage or expired token pauses sends, preserves queued work, and replays idempotently.
- Retention: delete or anonymise leads older than `LEAD_RETENTION_DAYS`, erase on request (`§S3`), without touching audit entries needed for evidence beyond what the owner approved.
- Opted-out leads receive no jobs; pending jobs for them are cancelled (`21`).

## Task
Implement: a job claim query that is safe with more than one worker process (row locking with skip-locked semantics or equivalent in the chosen stack); a loop with a configurable poll interval and a stop signal; per job: send via the port, record the result through the F2/F4 recorders, schedule the next attempt with capped exponential backoff plus jitter (injected random), stop at `PROVIDER_MAX_ATTEMPTS` or on a permanent failure with a sanitised reason; `unknown-outcome` retries with the same key and never counts as accepted; a circuit pause (pause all sends after N consecutive permanent failures; resume by operator action or configuration) if LQ-04 approved it; graceful shutdown that finishes the current job; a daily retention job as a separate entry; metrics/log lines for queue depth, oldest job age and failures without personal data; an operator view of failed jobs with retry that reuses the key.

## Process
1. **Explore (read-only):** read the attached docs, job tables, F2/F4 recorders, the sender port.
2. **Plan:** at most 6 bullets (approach, files, tests, risks). If a gate is open, ask and stop. Prefer the simplest mechanism (single process, no queue product).
3. **Tests first:** failing integration tests (real PostgreSQL, fake sender, fake clock) named by case ID; show them fail for the right reason.
4. **Implement:** smallest passing change.
5. **Verify:** formatter, linter, typecheck, tests, audit; run the worker locally against the fake provider and show a processed job.
6. **Self-review the diff:** remove unneeded code; list files outside *Produces*.

Tests first:
- `LQ-F2-F` a failing send leaves the conversation retryable: the job is rescheduled with backoff, then succeeds on the next attempt without a duplicate message.
- `LQ-F4-F` transient failures stop at the attempt limit and the handoff becomes `handoff_failed` with no notified status; a permanent failure stops at once.
- `LQ-X3` accepted-but-no-response: retry uses the same key and the fake receives one message in total.
- Two workers started against one job table process each job once (integration).
- Backoff is deterministic under an injected clock and random source; a job never runs before its `runAfter` time.
- `LQ-X6` retention job deletes or anonymises only leads past `LEAD_RETENTION_DAYS`, cancels their pending jobs, and logs no personal data; an erase-on-request call removes answers, consent events (per the approved rule) and export references.
- Shutdown signal during a job completes the job and exits cleanly.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: loop and claim function small, pure `nextAttemptAt(attempt, rng, clock)`, no queue framework, no class hierarchy.
- Standards for this stage: `§S5` (timeouts, capped backoff with jitter, graceful shutdown, no false success), `§S6` (idempotent keys, indexes on due jobs), `§S3` (retention schedule, erasure), `§S7` (injected clock/random; no sleep-based waits), `§S1` Logging (no payloads).
- Do not build: a distributed queue product, cron-as-a-service, scheduled marketing sends, bulk outreach, delayed campaign messages, auto-retry of permanent failures, any hidden admin endpoint to trigger jobs.
- No new dependency unless `PLAN.md` names it. If needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. If a test looks wrong, stop and explain.
- Treat job `lastError` strings as data; store sanitised codes only.
- Do not change protected files; none are listed in *Produces*.
- The retention job must run in a dry-run mode first and log counts only.

## Acceptance (done means)
- [ ] The tests above pass, named by case ID
- [ ] No duplicate message after retry in the fake sender log
- [ ] Permanent failure is visible to the operator and does not auto-retry
- [ ] Retention job dry run and real run behave as tested
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: `§S5` timeouts/backoff, `§S3` retention
- [ ] Diff contains only this stage; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none expected), (5) assumptions, (6) open questions, (7) human review focus: claim query, retry limits, retention deletion logic. Propose `feat(worker): add job worker with retries and retention` and a PR description.

## Stop and ask if
The host cannot run a long-lived worker; retention days or action is not approved; the owner wants scheduled sends to leads; erase behaviour on audit entries is undecided.
