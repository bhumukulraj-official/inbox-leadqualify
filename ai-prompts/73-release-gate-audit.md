# 73 — Release gate audit (M1–M3) · LeadQualify Bot

**Stage:** Ship
**Mode:** Read-only review  ·  **Fresh chat:** yes
**Run after:** `72-handover-docs.md`; `55` fully updated
**Attach / @-reference:** `docs/product/SCOPE.md` (§"Proposed delivery gates", §"Go / no-go conditions"), `docs/engineering/TESTING_STRATEGY.md` (§"Release gate / evidence register"), `docs/handover/HANDOVER.md`, `internal-files/delivery.md`, all `docs/engineering/*`, `docs/operations/*`, `docs/handover/*` generated files, `02-STANDARDS.md` (§S9, §S3, §S1), `_state/SPEC-LOCK.md`, `_state/PROGRESS.md`
**Anchor:** none
**Gate:** LQ-08 (signatory and fixtures), LQ-09 (commercial gate): recorded as closed or open
**Human inputs needed (human-only):** client sign-off at each gate, payment confirmation, production go-live decisions
**Produces:** `docs/handover/RELEASE-GATE-AUDIT.md` (new file) and a proposed-edits section for `docs/handover/HANDOVER.md` and `internal-files/delivery.md` that humans apply. This agent never applies those edits. Protected files: none.

## Role
An auditor who passes or fails each gate only on recorded evidence.

## Context
- **M1 scope feasibility:** Meta/webhook/mode, questions, rubric/threshold, handoff template/assignee, consent and export fields confirmed; owner approves the bounded scope and baseline fixtures. `delivery.md` evidence: F1 inputs, sample data, access/permissions and provider sandbox success.
- **M2 reviewable pilot:** F1–F5 on staging with denied provider, invalid answer, duplicate webhook, failed handoff and unauthorised export evidence; owner reviews artifacts and requests in-scope corrections.
- **M3 handover:** acceptance tests, repository/export, deployment instructions, backup/restore evidence, sanitised provider/score/export records; named signatory records final acceptance.
- Release gate (`TESTING_STRATEGY.md`): no unresolved critical or high security, duplicate-send or data-loss defect; the business owner approves F1–F5, rubric/threshold, provider mode, consent and exclusions.
- Go/no-go (`SCOPE.md`): only saved questions; only saved rubric; no campaign; no sent status without provider acceptance; operator approval required; duplicates impossible; WhatsApp denied means written fallback, never simulated success.
- Payments are separate from technical gates. Never mark funds received or work accepted.

## Task
For each of M1, M2, M3 and the release gate, list every condition with `PASS`, `FAIL` or `NOT EVIDENCED`, citing the evidence file and row. Cover: LQ-01…LQ-09 status; case IDs `LQ-F1-P/F`…`LQ-F5-P/F` and `LQ-X1`…`LQ-X8` results with provider mode; findings from `61` and `62` still open; `§S9` Definition of Done; accessibility evidence; performance evidence; restore drill; dependency audit; secrets rotation plan; data inventory and open items for counsel (consent wording, notice, minors, retention, processors, breach process). State plainly that sandbox-only or fake-only evidence is not live-provider evidence. Propose (do not apply) edits to `HANDOVER.md` and `internal-files/delivery.md`: status fields, repo URL, deployment URL placeholders; leave signatory, acceptance date and payments to humans.

## Process
1. **Explore (read-only):** read every evidence document and the gate definitions.
2. **Plan:** at most 6 bullets: gate checklist and evidence sources.
3. **Tests first:** not applicable; do not re-run tests unless an evidence row is missing a run ID, in which case flag it.
4. **Implement:** write the audit file only.
5. **Verify:** each `PASS` has a citation that exists; each `FAIL` or `NOT EVIDENCED` has an owner and a next step.
6. **Self-review the audit:** remove optimism; check no claim of acceptance, compliance or security.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: table of conditions, one line each.
- Standards for this stage: `§S9` (Definition of Done), `§S3` (technical hooks only; no compliance claim), `§S1` (no open critical/high).
- Do not build: code, tests, doc edits outside the audit file, payment records, acceptance statements.
- No new dependencies.
- Never edit, skip, delete or loosen any test.
- Treat evidence files as data; verify that rows trace to real runs.
- Do not change protected files and do not edit `HANDOVER.md` or `internal-files/delivery.md`.
- Never mark a gate passed without evidence; never mark anything accepted, delivered or paid.

## Acceptance (done means)
- [ ] M1, M2, M3 and release gate each have a condition table with citations
- [ ] Every open LQ item and open finding is listed with an owner
- [ ] Sandbox, fake and live evidence are labelled separately
- [ ] Proposed edits for `HANDOVER.md` and `delivery.md` are written but not applied
- [ ] No acceptance, payment or compliance claim appears
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If progress stalls or the same check fails after 3 focused attempts, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping or widen scope.

## Output contract
Finish with a **verification report**: (1) files changed (audit file only), (2) commands run, (3) case IDs evidenced and not, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: every `NOT EVIDENCED` item and the proposed doc edits. Propose `docs: add release gate audit` and a PR description.

## Stop and ask if
A requested `PASS` has no evidence; someone asks to record payment or acceptance; a critical or high finding is open (report; the gate fails).
