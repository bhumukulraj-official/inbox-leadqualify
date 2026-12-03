# Handover — LeadQualify Bot

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹33,000 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F5 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for WhatsApp conversation, questionnaire, scoring, approved handoff and export |
| Live/staging application and worker | Not deployed | HTTPS URL, operator access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| WhatsApp provider and credentials | Not configured | Client-owned number/templates, sandbox/live evidence and rotated secrets |
| Private lead export | Not configured | CSV/JSON samples, access policy and retention |
| Operational transfer | Not performed | Commands, worker/queue, monitoring, backup owner and incident runbook |
| Final client acceptance | Not recorded | Named sales/owner signatory and approval date |

## Product-specific artifacts to verify

- Verified inbound WhatsApp conversation with campaign mapping, duplicate-event protection and opt-out handling.
- Fixed versioned questionnaire with answer validation and invalid-answer behavior.
- Editable versioned rubric, deterministic score breakdown and qualification threshold/re-score policy.
- Operator-approved qualified handoff and assignee notification with provider delivery/failure status; retry evidence shows no duplicate message.
- CSV/JSON export with score/rubric version, answers, consent/opt-out and handoff status; unauthorized lead/worker/export access is denied.
- Written provider-denied fallback; no simulated conversation or handoff success.

## Open integration/compliance gates

- LQ-01: WhatsApp provider, business number, inbound webhook and sandbox/live eligibility — Client owner + provider — **Open — blocker**.
- LQ-02: question set/version, answer types, invalid-answer and opt-out behavior — Client sales owner — **Open — blocker**.
- LQ-03: rubric weights, qualification threshold and re-score policy — Client sales owner — **Open — blocker**.
- LQ-04: handoff assignee, notification template/approval and delivery/retry semantics — Client sales owner + provider — **Open — blocker**.
- LQ-05: consent/opt-out wording, retention and CSV/JSON fields — Client owner — **Open — blocker**.
- LQ-06: real WhatsApp conversation, approved handoff notification and export included — Studio lead + Client owner — **Resolved for this pilot**.
- LQ-07: fallback if WhatsApp access is denied — Studio lead + Client owner — **Open — blocker**.
- LQ-08: named acceptance signatory and representative conversation fixtures — Client owner — **Open — blocker**.
- LQ-09: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, worker configuration, redacted `.env.example`, migrations, provider/question/rubric/template versions, synthetic fixtures, CSV/JSON samples and known limitations. Invite the client to its own hosting and WhatsApp/Meta account rather than emailing passwords. Rotate temporary provider/session secrets and remove developer access only after the client verifies conversation, scoring, handoff/export and restore. Confirm conversation/answer/score/consent/handoff/export retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F5 pass/fail records, provider sandbox/live mode, event/message/lead/handoff IDs, score/export evidence, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed LeadQualify Bot WhatsApp qualification pilot for one campaign**. Do not call it built, provider-approved or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed lead/conversation data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm provider/fallback, questions/rubric/handoff/consent/export, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
