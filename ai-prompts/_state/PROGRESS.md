# PROGRESS — LeadQualify Bot

Build agents update this file at the end of every stage. Status values for prompts: `NOT STARTED`, `IN PROGRESS`, `DONE (green run)`, `BLOCKED (gate)`. For case IDs: `NOT RUN`, `PASS (fake only)`, `PASS (sandbox)`, `PASS (live)`, `FAIL`. Never mark a case passed without a recorded run in `docs/engineering/TEST_EVIDENCE.md`.

Case IDs `LQ-F1-P` … `LQ-F5-F` come from `docs/engineering/TESTING_STRATEGY.md`. IDs `LQ-X1` … `LQ-X8` are derived from that file's "State, provider and scoring checks" and "Security and operational checks" sections and from `docs/product/PRD.md` acceptance bullets (see the list below the tables).

## Prompts

| Prompt | Stage | Status | Last commit / PR | Notes |
|---|---|---|---|---|
| 10-discovery-spec-lock | Start | NOT STARTED | | |
| 11-plan | Start | NOT STARTED | | |
| 12-scaffold | Start | NOT STARTED | | |
| 13-ci-guardrails | Start | NOT STARTED | | |
| 14-data-model | Start | NOT STARTED | | |
| 15-auth-permissions | Start | NOT STARTED | | |
| 16-cross-cutting-foundations | Start | NOT STARTED | | runs before any 20+ |
| 20-feature-F1 | Build | NOT STARTED | | golden example |
| 21-feature-F2 | Build | NOT STARTED | | |
| 22-feature-F3 | Build | NOT STARTED | | |
| 23-feature-F4 | Build | NOT STARTED | | |
| 24-feature-F5 | Build | NOT STARTED | | |
| 30-integration-whatsapp | Build | NOT STARTED | | |
| 35-background-work | Build | NOT STARTED | | |
| 38-ui-states-and-a11y | Build | NOT STARTED | | |
| 39-privacy-consent-retention | Build | NOT STARTED | | |
| 50-unit-test-gap-pass | Test | NOT STARTED | | |
| 51-integration-tests | Test | NOT STARTED | | |
| 52-e2e-acceptance | Test | NOT STARTED | | |
| 53-negative-security-privacy-tests | Test | NOT STARTED | | fresh chat |
| 54-concurrency-idempotency-resilience | Test | NOT STARTED | | |
| 55-test-evidence-register | Test | NOT STARTED | | rerun after 56, 57, 70, 71 |
| 56-accessibility-and-responsive-checks | Test | NOT STARTED | | |
| 57-performance-smoke | Test | NOT STARTED | | |
| 60-self-review-and-human-pass | Review | NOT STARTED | | per stage |
| 61-security-review | Review | NOT STARTED | | |
| 62-independent-review | Review | NOT STARTED | | fresh chat |
| 63-supply-chain-and-license-audit | Review | NOT STARTED | | |
| 70-deployment-staging | Ship | NOT STARTED | | human-only inputs |
| 71-backup-restore-runbook | Ship | NOT STARTED | | |
| 72-handover-docs | Ship | NOT STARTED | | |
| 73-release-gate-audit | Ship | NOT STARTED | | |
| 90-bugfix | Utility | NOT STARTED | | on demand |
| 91-change-request | Utility | NOT STARTED | | on demand |
| 92-resume-context | Utility | NOT STARTED | | on demand |
| 93-dependency-update | Utility | NOT STARTED | | on demand |

## Acceptance cases

| Case ID | Behaviour | Owning prompt(s) | Level(s) | Status |
|---|---|---|---|---|
| LQ-F1-P | Valid signed inbound event creates one lead/conversation with provider thread, campaign, consent state | 20; journey in 52 | integration (+ unit verifier); e2e | NOT RUN |
| LQ-F1-F | Invalid signature, unknown campaign, malformed, duplicate, cross-campaign, no fake lead on outage | 20; 53 | unit, integration | NOT RUN |
| LQ-F2-P | Next saved question sent, valid answer advances, opt-out stops sends | 21; 39; journeys in 52 | unit, integration; e2e | NOT RUN |
| LQ-F2-F | Invalid answer does not advance, send failure retryable, lead/worker cannot alter questions | 21; 35; 53 | unit, integration | NOT RUN |
| LQ-F3-P | Saved answers + rubric version produce expected score, breakdown, status | 22; journey in 52 | unit, integration; e2e | NOT RUN |
| LQ-F3-F | Invalid rubric, unmapped or missing answer blocks scoring; lead cannot see/edit rubric; cross-business denied | 22; 53 | unit, integration | NOT RUN |
| LQ-F4-P | Operator approves qualified handoff, one notification, provider ID/status visible | 23; 30; journey in 52 | integration, contract; e2e | NOT RUN |
| LQ-F4-F | Unqualified/self-approval rejected; failures leave `handoff_failed`; retry no duplicate | 23; 35; 54; 53; journey in 52 | unit, integration; e2e | NOT RUN |
| LQ-F5-P | CSV/JSON has required fields and audit record | 24; journey in 52 | unit, integration; e2e | NOT RUN |
| LQ-F5-F | Empty state, retryable failure, non-operator denied, formula cells escaped | 24; 53; journey in 52 | unit, integration; e2e | NOT RUN |
| LQ-X1 | Every legal and illegal state transition (incl. `opted_out`, `handoff_failed`, unqualified export) | 16; 21; 22; 23; 50; 54 | unit, integration | NOT RUN |
| LQ-X2 | Inbound event replay twice gives one lead/answer effect; raw-body signature; persist-before-acknowledge | 20; 54 | integration | NOT RUN |
| LQ-X3 | Handoff timeout after provider acceptance, retry with same key, no duplicate notification | 23; 35; 54 | integration | NOT RUN |
| LQ-X4 | Rubric boundary values, missing answers, weight/threshold changes, re-score policy; versions retained in score/export | 22; 50 | unit | NOT RUN |
| LQ-X5 | Lead cannot read rubric/score/others/handoff; worker cannot approve/change rubric; operator cannot cross business | 15; 53 | integration | NOT RUN |
| LQ-X6 | Logs/exports exclude secrets and unapproved personal fields; consent, opt-out, retention verified | 16; 30; 35; 39; 53; 71 | unit, integration | NOT RUN |
| LQ-X7 | Staging smoke, backup restore, one representative conversation → score → handoff → export; sandbox vs live labelled | 70; 71; 55 | staging/manual | NOT RUN |
| LQ-X8 | Denied provider access handled per written fallback; no simulated success | 30; 70; 73 | integration, staging/manual | NOT RUN |

Derived IDs: `LQ-X1` = state and action rules in `PILOT_SPEC.md`, "Verify every transition" in `TESTING_STRATEGY.md`. `LQ-X2` = "Replay each inbound event twice". `LQ-X3` = "Simulate handoff timeout after provider acceptance". `LQ-X4` = "Test rubric boundary values". `LQ-X5`, `LQ-X6`, `LQ-X7` = "Security and operational checks". `LQ-X8` = `PRD.md` "Prove denied Meta access" and `SCOPE.md` go/no-go (WhatsApp denied).

## Decisions and deviations

(empty — build agents add dated entries: ID, decision, approver, effect. Approved deviations from the docs also get an ADR.)
