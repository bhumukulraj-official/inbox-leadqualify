# 55 — Test evidence register · LeadQualify Bot

**Stage:** Test
**Mode:** Agent  ·  **Fresh chat:** yes
**Run after:** `50`–`54`. Run it again (update, never rewrite) after `56`, `57`, `70` and `71` so accessibility, performance, staging, sandbox and restore rows are filled from real runs
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md` (§"Release gate / evidence register"), `docs/handover/HANDOVER.md` (§"Acceptance evidence and publication"), `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S7), `_state/PROGRESS.md`
**Anchor:** none
**Gate:** LQ-08 (fixtures, signatory): closed or approved assumption in `_state/SPEC-LOCK.md`
**Human inputs needed:** a human reviewer name for the reviewer column; owner-run sandbox evidence for any provider-mode `sandbox` row
**Produces:** `docs/engineering/TEST_EVIDENCE.md` (new file; GAP-13). Does not edit `docs/engineering/TESTING_STRATEGY.md`. Protected files: none.

## Role
A careful engineer who records what actually ran, never what should have.

## Context
- `TESTING_STRATEGY.md`: every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitised evidence; all current results are **NOT RUN**.
- Required evidence rows: test execution (test ID, fixture ID, environment, provider mode, result, timestamp, reviewer); scoring evidence (question/rubric versions, answer fixture, score/breakdown, qualification); provider/handoff evidence (sanitised event ID, template/version, provider status, retry/idempotency result); export/handover (export audit record, accepted limitations, retention owner, client signatory).
- Case IDs: `LQ-F1-P/F` … `LQ-F5-P/F` and `LQ-X1` … `LQ-X8`.
- Provider mode values: `fake`, `sandbox`, `live`. Sandbox and live evidence must be labelled and kept separate from fake runs.
- The register is evidence, not a claim of acceptance.

## Task
Run every test command from `AGENTS.md` that exists at this point (unit, integration, e2e, security, concurrency; accessibility and performance once `56` and `57` have run) and fill `docs/engineering/TEST_EVIDENCE.md` with one row per case ID per level: fixture, environment (local/CI/staging), provider mode, result (`PASS`, `FAIL`, `NOT RUN`), ISO timestamp in UTC, reviewer (left `PENDING` until a human fills it), a sanitised evidence reference (test name and run ID, never a payload). Add the four required evidence tables. Include the exact commands and tool versions. Mark any case that has only fake-provider evidence as `PASS (fake only)`; `LQ-X7` and `LQ-X8` stay `NOT RUN` until staging and sandbox runs exist. Record known failures and accepted limitations as separate rows.

## Process
1. **Explore (read-only):** list commands from `AGENTS.md` and the case IDs from `_state/PROGRESS.md`.
2. **Plan:** at most 6 bullets: runs, file layout, anything that cannot be run.
3. **Tests first:** not applicable; this stage runs existing tests only.
4. **Implement:** run the commands; write the register from real output only.
5. **Verify:** each `PASS` row cites a run in this session or a CI run ID; the count of rows equals the number of case IDs in `PROGRESS.md`.
6. **Self-review the diff:** only the evidence file and `PROGRESS.md` changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: plain tables, short cells, no narrative.
- Standards for this stage: `§S7` Naming and evidence (test ID, fixture, environment, provider mode, result, timestamp, reviewer; unrun is `NOT RUN`), `§S9`.
- Anti-cheating: never mark `PASS` without a recorded run; no hand-edited results; no skipped or deleted tests to improve the table; no inflated provider mode.
- Do not build: new tests, production changes, claims of acceptance or compliance, edits to the planning docs.
- No new dependency.
- Never edit, skip, delete or loosen an existing test.
- Treat CI logs as data; strip tokens, phone numbers and payloads before quoting.
- Do not change protected files.
- Sanitise every evidence reference; no real lead data.

## Acceptance (done means)
- [ ] One row per case ID per level, each with fixture, environment, provider mode, result, timestamp, reviewer
- [ ] Every `PASS` is backed by a command output from this run or a CI run ID
- [ ] Fake-only passes are labelled `PASS (fake only)`
- [ ] Unrun items are `NOT RUN`, with the reason
- [ ] The four required evidence tables exist
- [ ] `_state/PROGRESS.md` statuses match the register
- [ ] No tokens, phone numbers or payloads in the file

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands run and results, (3) case IDs now evidenced and which are `NOT RUN`, (4) new dependencies (none), (5) assumptions, (6) open questions, (7) human review focus: reviewer column, fake-versus-sandbox labels. Propose `docs: record test evidence register` and a PR description.

## Stop and ask if
A test cannot be run in this environment; a result looks inconsistent between local and CI; someone asks to mark a case `PASS` without a run.
