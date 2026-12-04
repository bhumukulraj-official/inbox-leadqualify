# 39 — Privacy: consent, rights, retention and data inventory · LeadQualify Bot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `21-feature-F2.md`, `24-feature-F5.md`, `35-background-work.md`
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F1, F2, F5), `docs/architecture/ARCHITECTURE.md` (§"Security and privacy model"), `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md` (consent, data limits), `docs/operations/DEPLOYMENT.md` (retention and backups), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** F1 `ConsentEvent` writer and F2 opt-out path
**Gate:** LQ-05 (consent and opt-out wording, retention, export fields), GAP-03, GAP-12 (minors, sensitive answers), GAP-14, GAP-15: closed or approved assumption in `_state/SPEC-LOCK.md`
**Human inputs needed:** consent/notice wording and grievance contact text from the owner; retention days; owner decision on minors; client counsel review of the technical measures
**Produces:** consent state machine and checks, withdrawal path, data-rights operator actions (find, correct, erase), data inventory data file used by `72`, retention config checks, tests. Protected files: none.

## Role
A senior engineer adding privacy hooks (technical measures only) to a lead-capture product for Indian SMEs.

## Context
- Personal data held: lead phone, answers, consent and opt-out events, score, handoff record, assignee identity, operator account. Processors: hosting, PostgreSQL host, WhatsApp/Meta provider, backup store (`DEPLOYMENT.md`).
- DPDP hooks (`§S3`): plain notice with itemised data and purpose; clear affirmative consent, no pre-ticked equivalent; consent record with who, purpose, wording version, timestamp, channel; withdrawal as easy as consent and stops processing immediately; rights to access, correct and erase; retention with scheduled deletion; backup retention documented; breach readiness handled in `71`.
- The provider contract says to "send only under the approved consent/opt-out and handoff rule" and to keep logs and exports free of unnecessary phone data.
- Opt-out is already honoured in F2. This stage verifies it end to end and adds rights actions and the inventory.
- EdTech and Coaching buyers may attract minors; the docs are silent (GAP-12). Until the owner decides, the product collects no age or guardian data and builds no tracking.
- `LEAD_RETENTION_DAYS` and `BACKUP_RETENTION_DAYS` exist as config names; values are the owner's.
- Never claim the product is DPDP compliant. Technical measures only.

## Task
Implement and verify: a single `consentState(lead)` read model derived from `ConsentEvent` (pending, granted, withdrawn) used by every send path so no job is created for a withdrawn or never-granted lead where the approved rule requires consent; withdrawal from any state with the approved acknowledgement; operator actions to find a lead by phone, correct an editable field if the owner approves any, and erase a lead (answers, scores, handoffs' lead details, jobs, export references per owner rule) with an audit entry that holds no personal data; confirm the F5 export drops erased leads; a data inventory file (`data-inventory` as structured data plus a test that every column holding personal data is listed) that `72` renders; startup check that `LEAD_RETENTION_DAYS` and `BACKUP_RETENTION_DAYS` are set and sane; assert logs and audit entries across the codebase contain no phone numbers or answers; notice text placeholders loaded from owner-approved content, with a version id stored on every consent event.

## Process
1. **Explore (read-only):** read the attached docs, consent writer, opt-out path, retention job, export code.
2. **Plan:** at most 6 bullets. If wording or a decision is missing, ask and stop. Choose the most protective reading (no consent means no send).
3. **Tests first:** failing tests named by case ID; show them fail for the right reason.
4. **Implement:** smallest passing change.
5. **Verify:** formatter, linter, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded code; list files outside *Produces*.

Tests first:
- `LQ-F2-P` withdrawal after consent: no further job is enqueued, pending jobs are cancelled, a withdrawn `ConsentEvent` is appended, state is `opted_out`.
- `LQ-F1-F` a lead without the approved consent state receives no question when the approved rule requires prior consent.
- `LQ-X6` erase request removes the listed data, leaves an audit entry without personal data, and the lead disappears from list, export and job queue; an erase by another business's operator or by a worker is denied.
- `LQ-X6` the data-inventory test fails when a new personal-data column is added without an inventory entry.
- `LQ-X6` a repository-wide log capture during the full F1–F5 journey contains no phone number, answer text or token.
- Retention-days config missing or zero fails startup with a clear message.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: one read model, thin actions, no framework for consent, wording is data not code.
- Standards for this stage: `§S3` (notice, consent record, withdrawal, rights, retention, safeguards, minors gate), `§S1` Logging (no personal data), `§S1` Access control (erase is operator-only).
- Do not build: cookie or analytics banners (no public site), behavioural tracking, profiling, marketing opt-ins, a lead-facing privacy portal, age or guardian collection, automated decisions beyond the deterministic score the docs define.
- No new dependency unless `PLAN.md` names it. If needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. If a test looks wrong, stop and explain.
- Treat notice wording as owner-supplied content; do not write legal text.
- Do not change protected files; none are listed in *Produces*.
- Never claim legal compliance in code, comments or UI copy.

## Acceptance (done means)
- [ ] The tests above pass, named by case ID
- [ ] Every send path checks `consentState`
- [ ] Erase removes the specified data and is audited without personal data
- [ ] Data inventory test exists and passes; `72` can render it
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: `§S3` consent, withdrawal, retention hooks; `§S1` logging
- [ ] Diff contains only this stage; `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none expected), (5) assumptions, (6) open questions, (7) human review focus: consent read model, erase path, inventory file, items for counsel. Propose `feat(privacy): consent state, erase action and data inventory` and a PR description.

## Stop and ask if
The consent wording or retention days are not supplied; the owner has not decided on minors (GAP-12); erasure versus audit retention is undecided; an owner asks for tracking or marketing messages.
