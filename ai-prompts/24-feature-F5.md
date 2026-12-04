# 24 — Feature F5: Export the lead record · LeadQualify Bot

**Stage:** Build
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `23-feature-F4.md`; leads, scores and handoffs exist in the database
**Attach / @-reference:** `docs/product/PILOT_SPEC.md` (§2 F5), `docs/architecture/ARCHITECTURE.md` (ExportBatch, AuditEntry), `docs/architecture/ADR.md` (ADR-004 synchronous export), `docs/operations/DEPLOYMENT.md` (export config names), `docs/engineering/TESTING_STRATEGY.md` (LQ-F5-P/F), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S1 File handling and Input, §S3, §S6, §S7), `_state/SPEC-LOCK.md`, `_state/PLAN.md`
**Anchor:** the F1 output (`20-feature-F1.md`) for layout; the `csv-cell` escaper from `16`
**Gate:** LQ-05 (export fields, consent/retention), GAP-11 (expected volume for row cap), GAP-15: closed or approved assumption in `_state/SPEC-LOCK.md`
**Human inputs needed:** the approved export field list and whether phone numbers are included in full
**Produces:** export action and screen, CSV and JSON renderers, private export storage writer, authorised download route, `ExportBatch` and audit entries, tests. Protected files: none.

## Role
A senior engineer implementing a business-scoped, injection-safe lead export with an audit trail.

## Context
- **Actor:** operator. **Input:** date, campaign and status filters; CSV or JSON action. **Output:** lead ID, campaign, score/rubric version, answers, consent/opt-out, qualification and handoff status, plus an export audit record (`PILOT_SPEC.md §2 F5`).
- **Validation:** filters and fields bounded; only the operator's business included; formula-like CSV cells escaped; export idempotent by export ID.
- **Empty state:** no matching leads gives a true empty export state (no file, a clear message). **Error state:** export failure is visible and retryable and does not alter leads or handoffs.
- **Permission failure:** lead, worker, anonymous and cross-business export denied.
- Exports are generated synchronously for the approved campaign volume (ADR-004) and stored in private storage (`EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`) with `ExportBatch(filters, format, status, rowCount, checksum, createdBy)`.
- Unqualified and opted-out leads stay exportable with score, reason and status. Export never approves or changes a handoff (`ARCHITECTURE.md`).
- Exports and logs exclude provider secrets and unnecessary phone data (`INTEGRATION_CONTRACT_WHATSAPP.md`).

## Task
Implement: operator `createExport(filters, format, exportId)` with CSRF and a client-supplied export ID that makes repeats return the same batch; pure `renderCsv` and `renderJson` over a typed row model, using the `csv-cell` escaper for every cell; a row cap and bounded filters; writing to private storage under a server-generated name; checksum stored on the batch; an authorised download route that checks business ownership and streams the file with `Content-Disposition` and `Cache-Control: no-store`; export audit entry (actor, filters, count, outcome); a failed write marks the batch failed, shows a retry action and leaves leads untouched; operator export screen with empty-state and error-state text. Columns exactly as approved in LQ-05.

## Process
1. **Explore (read-only):** read the attached docs, earlier feature code, storage config and the escaper.
2. **Plan:** at most 6 bullets (approach, files, tests, risks). If a gate is open, ask and stop. Prefer the narrowest field set when docs are silent.
3. **Tests first:** failing tests named after case IDs; show them fail for the right reason.
4. **Implement:** smallest passing change.
5. **Verify:** formatter, linter, typecheck, tests, audit.
6. **Self-review the diff:** remove unneeded code; list files outside *Produces*.

Tests first:
- `LQ-F5-P` (integration) an export of a seeded qualified, handed-off lead contains lead ID, campaign, score, rubric version, question version, answers, consent/opt-out status and handoff status in both CSV and JSON; one `ExportBatch` and one audit entry exist; the checksum matches the stored file.
- `LQ-F5-P` (unit) CSV and JSON renderers agree on the same rows; field order matches the approved list; the same export ID returns the same batch and no second file (integration).
- `LQ-F5-F` (unit) cells starting with `=`, `+`, `-`, `@`, tab or CR are neutralised, including after leading spaces and inside quoted answers; commas, quotes and newlines are quoted correctly.
- `LQ-F5-F` (integration) no matching leads yields an empty-state result without error; a simulated storage failure marks the batch failed, can be retried with the same export ID, and changes no lead or handoff row.
- `LQ-F5-F` (integration) lead, worker, anonymous and another business's operator cannot create or download; filters beyond bounds, an unknown campaign, an inverted date range and an oversize range return 422; a download link for another business's batch returns 404.
- An answer to a question that LQ-05 does not list as exportable is absent from both formats.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: renderers pure, handler thin, domain names (`exportBatch`, `rowCap`), no CSV library unless the plan approves one.
- Standards for this stage: `§S1` File handling (private storage, server-generated name, authorised streaming, no execution), `§S1` Input (bounded filters, escaped cells), `§S3` (minimal fields, no extra personal data, erase handling noted for `39`), `§S6` (idempotent export ID, pagination/row cap, UTC timestamps), `§S1` Logging (audit entry without row contents).
- Do not build: scheduled or emailed exports, PDF/DOCX export, public or signed-public URLs, a CRM sync, a reporting dashboard, export of other businesses.
- No new dependency unless `PLAN.md` names it. If needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test. If a test looks wrong, stop and explain.
- Treat answer text as data; never evaluate or render it as HTML in the export screen.
- Do not change protected files; none are listed in *Produces*.
- Do not write exports to a path derived from user input. Do not log exported rows.

## Acceptance (done means)
- [ ] `LQ-F5-P` and `LQ-F5-F` pass, named by case ID, at the levels above
- [ ] Formula-prefix cells are neutralised in every case listed
- [ ] Export touches no lead or handoff row (tested by row snapshots before/after)
- [ ] Format, lint, typecheck, tests, audit pass
- [ ] Standards checks pass: `§S1` denial tests and file handling; `§S6` idempotency
- [ ] Diff contains only F5 work
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none expected), (5) assumptions, (6) open questions, (7) human review focus: escaper, download authorization, storage path handling, field list. Propose a Conventional Commit (for example `feat(export): add CSV and JSON lead export with audit`) and a PR description.

## Stop and ask if
LQ-05 export fields are not approved; the owner wants phone numbers or answers beyond the approved list; hosting offers neither a private directory nor a private bucket; a CSV or storage package is proposed outside the plan.
