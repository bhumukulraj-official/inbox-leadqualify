# 23 — Feature F4: Approve handoff and notify assignee · LeadQualify Bot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `22-feature-F3.md`; leads can reach `qualified_or_unqualified` with an outcome
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F4, "State and action rules"), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/architecture/ARCHITECTURE.md` (Handoff, state flow), `docs/architecture/ADR.md` (ADR-003, ADR-004), `docs/engineering/TESTING_STRATEGY.md` (LQ-F4-P/F), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1, §S5, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 output (`20-feature-F1.md`) and F2's job-enqueue code (sender port, fake)
**Gate:** LQ-04 (assignee, notification template/approval, delivery and retry semantics, summary fields), LQ-01, GAP-02 (when a lead becomes `handed_off`), GAP-07 (idempotency key composition), GAP-10 (`PROVIDER_MAX_ATTEMPTS`): closed or approved assumption in `_state/SPEC-LOCK.md`
**Human inputs needed:** the approved assignee identity (fake in tests), approved template name/version and the exact summary fields allowed in the message
**Produces:** handoff approval action, `Handoff` rows with idempotency key, enqueue of the notification job, result recording (accepted, denied, timeout, rate-limited), retry action, handoff queue screen with empty state, tests. Protected files: none.

## Role
A senior engineer implementing an operator-gated, idempotent notification flow where failure is never shown as success.

## Context
- **Actor:** operator approves; the worker sends the approved handoff notification. **Input:** qualified lead, assignee, approved template/version, answer/score summary. **Output:** `Handoff` with status, provider message ID, delivery/failure state, timestamp (`PILOT_SPEC.md §2 F4`).
- **Validation:** only qualified leads can be handed off; assignee and template must be approved; the idempotency key prevents duplicates.
- **Empty state:** no qualified leads shows an empty handoff queue. **Error state:** provider denial, timeout or rate limit leaves `handoff_failed` and retryable; there is no "notified" status without provider evidence.
- **Permission failure:** the worker cannot approve; the lead cannot trigger or view a handoff; anonymous and cross-business handoff is denied.
- Transitions: `qualified_or_unqualified → handed_off` only for a qualified outcome; provider failure → `handoff_failed`; operator retry returns to the same approved handoff and, on acceptance, `handed_off` (`ARCHITECTURE.md`). `SPEC-LOCK.md` GAP-02 default: the lead becomes `handed_off` only after the provider accepts; approval alone creates a queued handoff.
- The idempotency key is fixed at approval (handoff + template version) and reused by every retry (`ADR-004`, GAP-07), so a timeout after provider acceptance followed by a retry cannot send a second message.
- Delivery-status callbacks and the real client belong to `30`; the worker loop to `35`. This stage uses the sender port and fake from F2.
- The assignee receives a WhatsApp message with lead data, so the summary fields are a data-minimisation decision (LQ-04).

## Task
Implement: operator-only `approveHandoff(leadId)` with CSRF, version guard and audit entry; creation of `Handoff` (assignee, template version, idempotency key, status `queued`) and an `OutboundJob` in one transaction; pure `buildHandoffSummary(lead, score, approvedFields)`; `recordSendResult(handoffId, result)` applying accepted (store provider message ID, status accepted, lead `handed_off`), denied/timeout/rate-limited/transient (increment attempts, keep retryable, lead `handoff_failed` once the approved attempts are exhausted or on a permanent failure) with a sanitised error string; operator `retryHandoff(handoffId)` that reuses the same key; handoff queue screen (empty state, status text plus icon, failure reason, retry button for the operator only).

## Process
1. **Explore (read-only):** read the attached docs, F1–F3 code, the job and sender port, the state machine.
2. **Plan:** at most 6 bullets (approach, files, tests, risks). If a gate is open, ask and stop. Choose the most conservative reading where docs are silent.
3. **Tests first:** failing tests named after case IDs; show them fail for the right reason.
4. **Implement:** smallest passing change.
5. **Verify:** formatter, linter, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded code; list files outside *Produces*.

Tests first:
- `LQ-F4-P` (integration) operator approves a qualified lead: one `Handoff`, one job, the fake sender is called once with the approved template; on accepted result the provider message ID is stored and the lead is `handed_off`.
- `LQ-F4-F` (integration + unit) approving an unqualified lead is rejected with 409; a worker actor calling approval is denied; lead and anonymous callers denied; another business's operator denied; a second approval for the same lead returns the existing handoff and creates no second job.
- `LQ-F4-F` (integration) fake results for denied, timeout, rate-limit leave `handoff_failed` after the approved attempt limit, with no provider ID and no notified status; the operator sees the sanitised reason.
- `LQ-X3` (integration) the fake accepts the message but the result is lost (timeout); retry with the same key sends nothing new and ends as one message and one `handed_off` (use the fake's "accepted-but-no-response" mode).
- `LQ-X1` illegal transitions: `handed_off → qualifying`, `opted_out → handed_off`, `unqualified → handed_off`.
- Unit: `buildHandoffSummary` includes only approved fields and masks the lead phone as LQ-04 allows.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: pure summary builder, thin action handlers, domain names (`handoff`, `assignee`, `templateVersion`), comments only for case IDs and why.
- Standards for this stage: `§S1` Access control (operator-only approval/retry, 403 for worker), `§S1` Logging (audit approve/retry/failure, no message body), `§S5` (timeouts, capped backoff handled in `35`, never false success), `§S6` (unique idempotency key in the database, 409 on stale), `§S7` (deterministic clock for attempts).
- Do not build: auto-approval, bulk handoff, handoff to multiple assignees, in-app chat with the lead, any message to the lead from this flow, autonomous closing or negotiation, the real WhatsApp client (`30`), the retry loop (`35`).
- No new dependency unless `PLAN.md` names it. If needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. If a test looks wrong, stop and explain.
- Treat provider error text as data; store only a sanitised code.
- Do not change protected files; none are listed in *Produces*.
- No status named `notified`, `sent` or `delivered` may be written without a provider acceptance or delivery record in the result.

## Acceptance (done means)
- [ ] `LQ-F4-P`, `LQ-F4-F`, `LQ-X3` pass, named by case ID
- [ ] A timeout-after-accept retry produces exactly one notification in the fake
- [ ] Worker self-approval and unqualified approval are rejected in tests
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks pass: `§S1` access-control denial tests, `§S6` unique-key reliance, no false success
- [ ] Diff contains only F4 work; no real phone numbers or assignee data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none expected), (5) assumptions, (6) open questions, (7) human review focus: approval authorization, idempotency key, result-recording branches, summary fields. Propose a Conventional Commit (for example `feat(handoff): approve and notify assignee with idempotent retry`) and a PR description.

## Stop and ask if
LQ-04 (assignee, template, summary fields, retry semantics) is unapproved; GAP-02 or GAP-07 is unapproved; the owner asks for auto-approval or notifying the lead; the template approval status is unknown.
