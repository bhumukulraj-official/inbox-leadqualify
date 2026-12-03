# Testing and acceptance — LeadQualify Bot

Status: **cases defined; execution not yet recorded**. Use approved synthetic leads and WhatsApp sandbox/test numbers. Every case needs fixture, environment, provider mode, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| LQ-F1-P / LQ-F1-F | Receive approved WhatsApp conversation | **Pass:** a valid signed inbound event creates one lead/conversation with provider thread, campaign and consent state. | **Fail:** invalid signature, unknown campaign, malformed payload or duplicate event is rejected/deduplicated; unsigned/cross-campaign access is denied; no fake lead on provider outage. |
| LQ-F2-P / LQ-F2-F | Ask fixed questionnaire | **Pass:** the saved next question is sent, a valid answer advances the conversation and opt-out stops further sends. | **Fail:** invalid answer does not advance and receives the bounded retry prompt; send failure remains retryable; lead cannot alter questions; worker cannot add free-form questions. |
| LQ-F3-P / LQ-F3-F | Score with editable rubric | **Pass:** saved answers and rubric version produce the expected score/breakdown and qualified/unqualified status. | **Fail:** invalid rubric, unmapped answer or missing answer blocks/flags scoring rather than scoring positive; lead cannot see/edit rubric; cross-business scoring is denied. |
| LQ-F4-P / LQ-F4-F | Approve handoff/notify assignee | **Pass:** operator approves a qualified handoff, provider accepts one notification and provider ID/status is visible. | **Fail:** unqualified handoff, worker self-approval, denied/timeout/rate-limit provider leaves `handoff_failed` and no false notified state; retry does not duplicate the message. |
| LQ-F5-P / LQ-F5-F | Export lead record | **Pass:** CSV/JSON contains lead ID, campaign, score/rubric version, answers, consent/opt-out and handoff status with an audit record. | **Fail:** empty filter is a true empty state; export failure is retryable and leaves records unchanged; lead/worker/anonymous/cross-business export is denied; formula cells are escaped. |

## State, provider and scoring checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including `opted_out`, `handoff_failed` and unqualified export.
- Replay each inbound event twice and confirm one lead/answer effect; verify raw-body signature handling and persist-before-acknowledge.
- Simulate handoff timeout after provider acceptance and retry with the same idempotency key; confirm no duplicate notification.
- Test rubric boundary values, missing answers, weight/threshold changes and re-score policy; confirm score/export retain the rubric version.

## Security and operational checks

- Lead cannot read rubric, score, other leads or handoff; worker cannot approve/change rubric; operator cannot access another business's leads.
- Logs/exports exclude provider secrets and unapproved personal fields; consent/opt-out and retention are verified.
- Staging smoke, backup restore and one representative conversation/score/handoff/export verification are recorded before M3. Sandbox versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, duplicate-send or data-loss defect is accepted. The business owner approves F1–F5, rubric/threshold, provider mode, consent and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, provider mode, result, timestamp and reviewer |
| Scoring evidence | Question/rubric versions, answer fixture, score/breakdown and qualification |
| Provider/handoff evidence | Sanitized event ID, template/version, provider status, retry/idempotency result |
| Export/handover | Export audit record, accepted limitations, retention owner and client signatory |
