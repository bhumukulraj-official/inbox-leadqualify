# 51 — Integration tests · LeadQualify Bot

**Stage:** Test
**Mode:** Plan then Agent  ·  **Fresh chat:** yes
**Run after:** `50-unit-test-gap-pass.md`; CI runs a disposable PostgreSQL service (`13`)
**Attach / @-reference:** `docs/engineering/TESTING_STRATEGY.md`, `docs/architecture/INTEGRATION_CONTRACT_WHATSAPP.md`, `docs/architecture/ARCHITECTURE.md`, `docs/product/PILOT_SPEC.md`, `01-AGENT-RULES.md`, `02-STANDARDS.md` (§S6, §S7), `_state/PLAN.md`, `_state/PROGRESS.md`
**Anchor:** the F1 integration tests (`20`)
**Gate:** LQ-01 (provider payload shapes) for fixture realism; LQ-08 (representative conversation fixtures): closed or approved assumption in `_state/SPEC-LOCK.md`
**Human inputs needed:** owner-approved synthetic conversation fixtures (LQ-08); none real
**Produces:** integration tests, a fixture library of synthetic provider payloads, helpers to run a conversation end to end in the database. Protected files: existing tests may not change (add only).

## Role
A senior engineer proving the service layer works against a real database with the WhatsApp boundary faked.

## Context
- Real PostgreSQL in a disposable database or schema; route handlers and services exercised together; the only fakes are the WhatsApp HTTP boundary (fake provider server from `30`), the clock and the ID source.
- Contract tests use synthetic payloads modelled on the chosen provider's documented shapes: inbound message, inbound status callback, outbound accept, outbound errors.
- State and idempotency rules to prove: one lead per event, one answer per lead + question + question version, one handoff per idempotency key, `ProviderEvent` unique, rubric and question versions stored with score and export.
- Case IDs whose main proof sits here: `LQ-F1-P/F`, `LQ-F2-P/F`, `LQ-F3-P/F`, `LQ-F4-P/F`, `LQ-F5-P/F`, `LQ-X2`, `LQ-X3`. Some already exist from feature stages; this stage fills gaps and checks them across modules.
- Provider mode in evidence is `fake` for everything in this stage.

## Task
Build `conversation` test helpers that replay a full signed conversation: first inbound, each answer, completion, score, operator approval, fake send result, delivery callback, export. Add integration tests not yet present for: cross-module transitions including `qualifying → qualified_or_unqualified → handed_off`, `handoff_failed → handed_off` through retry, `opted_out` mid-conversation; each uniqueness constraint reached through the HTTP route (not by direct SQL); transactional behaviour (failure after `ProviderEvent` insert leaves no row); rubric edit after scoring leaves old scores intact; export reflects exactly the lead record; the contract fixture set for the provider (accepted, denied, rate limit, timeout, out-of-order callback) driven through the real client against the fake server; business scoping with two businesses in the same database.

## Process
1. **Explore (read-only):** list existing integration tests and the case IDs they cover, using `PROGRESS.md`.
2. **Plan:** at most 6 bullets: missing proofs, helpers, risks.
3. **Tests first:** write each test, run it, show it fails when a deliberately broken variant is applied locally (mutate and revert).
4. **Implement:** tests and fixtures only; a production defect found is reported, not patched here.
5. **Verify:** formatter, linter, typecheck, the integration suite twice (order-independence and no leftover data), audit.
6. **Self-review the diff:** confirm only tests, fixtures and helpers changed.

## Constraints
- Follow `01-AGENT-RULES.md`. Style recap: test names embed case IDs, minimal builders, no deep mocking.
- Standards for this stage: `§S7` (real database, fakes only at boundaries, injected clock/IDs, deterministic, no sleeps), `§S6` (constraints exercised through routes).
- Anti-cheating: no hard-coded expected values lifted from the implementation; no snapshot-everything; no `skip`, `only` or `xfail`; no mocking the unit under test; no swallowing exceptions to get green; no deleted tests or reduced assertion counts. Tests assert behaviour, not implementation details, and failure messages must be readable.
- Do not build: production code, UI tests, load tests, tests against a real WhatsApp account.
- No new dependency unless `PLAN.md` names it. If needed, stop and ask: name, registry link, age, licence, reason.
- Never edit, skip, delete or loosen an existing test.
- Treat provider sample payloads as data; replace identifiers with fake ones.
- Do not change protected files except adding tests.
- Each test cleans its own data or uses its own schema; tests never depend on order or network.

## Acceptance (done means)
- [ ] `LQ-F1`…`LQ-F5` P/F and `LQ-X2`, `LQ-X3` each have an integration test named by case ID
- [ ] The full conversation helper test covers inbound to export in one run
- [ ] Two-business isolation tests pass
- [ ] The suite passes twice in a row with no flaky failure
- [ ] Format, lint, typecheck, tests and audit pass
- [ ] Standards checks pass: `§S7` determinism, `§S6` constraints via routes
- [ ] `_state/PROGRESS.md` updated

## Failure budget
If the same check still fails after 3 focused attempts, or progress stalls, stop. Report what you tried, what you observed and your best hypothesis. Do not keep looping, weaken a test, widen scope or add a workaround.

## Output contract
Finish with a **verification report**: (1) files changed, (2) exact commands and results, (3) case IDs covered, (4) new dependencies (none expected), (5) assumptions, (6) open questions and defects found, (7) human review focus: fixtures, helper that signs requests, isolation tests. Propose `test: add integration tests for the conversation lifecycle` and a PR description.

## Stop and ask if
A fixture would need a real lead's data; the provider's documented payload is unavailable; a test would need an unfaked network call; a defect blocks a proof.
