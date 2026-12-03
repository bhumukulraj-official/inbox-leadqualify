# Product requirements — LeadQualify Bot

Status: proposed for client confirmation. Budget envelope: ₹33,000. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Sales teams waste time on junk leads. The pilot must run one real WhatsApp qualification conversation with fixed questions and an editable score, then prove an operator-approved handoff and an exportable lead record.

## Users and intended result

- **Operator:** configures campaign/questions/rubric, reviews leads, approves handoff/notification, retries failures and exports.
- **Lead/respondent:** answers the fixed questions through their own WhatsApp conversation and may consent or opt out; cannot see scoring or other leads.
- **Worker/service:** verifies webhooks, asks saved questions, computes scores and sends approved notifications; cannot change rubric or approve handoff.
- **Anonymous/public:** no access. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Receive one approved WhatsApp sandbox/live conversation through a verified inbound webhook, with campaign mapping and duplicate-event protection.
2. **F2:** Ask the fixed, versioned qualification questionnaire, validate answers and honor opt-out.
3. **F3:** Score saved answers with the operator's editable, versioned rubric and qualification threshold.
4. **F4:** Let the operator approve a qualified handoff and notify the assignee through the approved provider path with delivery/failure status.
5. **F5:** Export lead ID, score/rubric version, answers, consent/opt-out and handoff status as CSV/JSON with duplicate-safe export and audit.

## Main user journey

A verified inbound WhatsApp message creates a lead and conversation. The worker asks only the saved questions, records valid answers and computes the score from the saved rubric. The operator reviews a qualified lead and approves the handoff; the worker sends the notification and records provider status. The operator exports the lead record. Duplicate webhooks do not create duplicate leads or answers, a failed handoff remains visible for retry, and the bot never negotiates, closes or runs a campaign.

Domain lifecycle proposal: `received → qualifying → qualified_or_unqualified → handed_off`, with `opted_out` and `handoff_failed` branches.

## Acceptance and success evidence

- Demonstrate F1–F5 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized provider, scoring and export evidence in the handover checklist.
- Prove denied Meta access, invalid answer, duplicate webhook, failed handoff send, unauthorized handoff and unauthorized export before go-live.
- Prove rubric boundary scores and that the score/export retain the question and rubric versions.
- No unsupported claims of lead quality, conversion uplift, autonomous selling or WhatsApp delivery guarantees. Agree numeric targets using client-approved representative conversations before acceptance.

## Dependencies and launch constraints

- The client supplies Meta onboarding/template approval, rubric weights/threshold, handoff assignee, consent/opt-out, export fields and the fallback if WhatsApp access is denied (`PILOT_SPEC.md` §3).
- The bot asks only saved questions, scores only the saved rubric and sends no campaign. Bulk outreach, omnichannel inbox and autonomous deal closing are excluded.
- If WhatsApp access is denied, the written fallback must be approved before build; simulated success is not acceptance evidence.

## Non-functional baseline

Use HTTPS, server-side secrets, secure operator sessions, verified webhooks, input limits and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable operator screens. Baseline workload is one business and one campaign, not an omnichannel SaaS. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. LQ-01 through LQ-05, LQ-07 and LQ-08 are unresolved build/acceptance blockers; LQ-09 is a commercial gate. LQ-06 records the resolved decision to include the real WhatsApp conversation, approved handoff and export at ₹33,000.
