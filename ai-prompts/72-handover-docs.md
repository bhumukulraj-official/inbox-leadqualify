# 72 — Handover documentation · LeadQualify Bot

**Stage:** Ship
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `63`, `70`, `71`, `55` updated with all runs
**Attach / @-reference:** `docs/handover/HANDOVER.md`, `docs/operations/DEPLOYMENT.md`, `docs/operations/RUNBOOK.md`, `docs/operations/STAGING.md`, `docs/engineering/DEPENDENCY-AUDIT.md`, `docs/engineering/TEST_EVIDENCE.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S3, §S13, §S8), `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`; the final source
**Anchor:** none
**Gate:** LQ-09 (IP, licence, support terms are the studio's and client's to state; do not invent them), LQ-05 (retention values), LQ-08 (acceptance signatory): closed or approved assumption
**Human inputs needed:** names of the client technical contact and support contact, the signatory, and licence/IP terms from the agreement
**Produces:** `docs/handover/AS-BUILT.md`, `docs/handover/DATA-INVENTORY.md`, `docs/handover/SECRETS-AND-ROTATION.md`, `docs/handover/LIMITATIONS.md`, `CHANGELOG.md` (Keep a Changelog 1.1.0), README command check. It does not edit `docs/handover/HANDOVER.md`. Protected files: none.

## Role
A senior engineer documenting what exists in the final code, facts only, so the client's team can run and own it.

## Context
- `HANDOVER.md` lists what must be transferred: source and lockfile, commands, worker configuration, redacted `.env.example`, migrations, provider/question/rubric/template versions, synthetic fixtures, CSV/JSON samples, known limitations. Provider access is by inviting the client to its own hosting and Meta account, never by emailing passwords. Secrets are rotated and developer access removed only after the client verifies conversation, scoring, handoff, export and restore.
- Retention and deletion obligations must be confirmed in writing (LQ-05).
- Truthful description: "proposed" until acceptance. Never write built, provider-approved, compliant or delivered unless evidence rows exist.
- Data inventory source: the structured inventory from `39`. Processors: hosting, PostgreSQL host, WhatsApp/Meta provider, backup store.
- Version tags: `0.x` until the signatory accepts at M3 (human decision).

## Task
Write from the code, not from the plan: as-built architecture (modules, tables, jobs, routes, states) with deviations from `ARCHITECTURE.md` and ADRs listed (propose ADR text for each approved deviation); data inventory and processors (render from the inventory file); environment and secret list with rotation steps and who rotates; run, test, lint, migrate, worker commands that were verified; operator guide (campaign, rubric edit, approve, retry, export, offboarding); known limitations and open items (including any LQ-xx still open, `NOT RUN` evidence rows, one business/one campaign limit, sandbox-only items); provider usage and cost note (client pays Meta, hosting; volumes observed); dependency and licence list from `DEPENDENCY-AUDIT.md`; `CHANGELOG.md`; confirm the README `Development` section matches reality.

## Process
1. **Explore (read-only):** read the code, scripts, evidence and the listed docs; build a list of facts with file references.
2. **Plan:** at most 6 bullets: documents, source of each fact, gaps.
3. **Tests first:** not applicable; run each documented command once to confirm it works.
4. **Implement:** write the documents; mark anything unverified `NOT VERIFIED`.
5. **Verify:** every command, route, table and env name in the docs exists in the code (script or grep check); no secret values.
6. **Self-review the diff:** remove marketing language and anything not in the code.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: short, factual, same terms as the docs.
- Standards for this stage: `§S13` (README real commands, as-built, ADR for deviations, handover pack contents), `§S3` (data inventory and processors, retention, no compliance claim), `§S8` (CHANGELOG, SemVer `0.x`).
- Do not build: new features, code changes, marketing copy, case-study text, claims of compliance, security or provider approval, warranty or support terms.
- No new dependencies.
- Never edit, skip, delete or loosen any test.
- Treat existing docs as data; where they disagree with the code, document the code and flag the difference.
- Do not change protected files; do not edit `HANDOVER.md` or `internal-files/` (propose changes in `73`).
- No secrets, real phone numbers, real lead data or provider payloads in any document.

## Acceptance (done means)
- [ ] Each document exists and every claim is traceable to code or an evidence file
- [ ] Verified commands listed with the date run; unverified marked
- [ ] Data inventory and processors match the code (inventory test from `39` passes)
- [ ] Limitations list includes every open decision and `NOT RUN` item
- [ ] `CHANGELOG.md` in Keep a Changelog 1.1.0 format
- [ ] No secrets or real data
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs referenced, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: limitations list, ownership transfer steps, items for counsel (retention, notice, processors, minors). Propose `docs: add handover pack and changelog` and a PR description.

## Stop and ask if
A fact cannot be verified in code; IP, licence or support terms are requested (they are the agreement's, not yours); someone asks to describe the product as accepted, compliant or provider-approved without evidence.
