# Pilot specification — LeadQualify Bot

Status: **Proposed for client confirmation**. Price: **₹33,000**. Buyer: Real Estate, EdTech, Coaching. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Sales teams waste time on junk leads. The buyer is a sales owner/operator at one real-estate, edtech or coaching business. The buyer pays the studio **₹33,000**; tax treatment is unconfirmed. The client pays WhatsApp/Meta, hosting and message fees directly.

### Current workflow and cost baseline

Today staff ask qualification questions manually, record answers in a sheet or CRM and notify the salesperson after a delay. Cost sits in repetitive chat handling, slow handoff and leads that are not followed up. Before M1, confirm lead volume, questions per lead, handling minutes, current CRM/tool spend and WhatsApp fees; no qualification accuracy or revenue uplift is claimed.

### Jobs to be done

1. Receive one approved WhatsApp sandbox/live conversation through an inbound webhook for one campaign.
2. Ask the fixed qualification questionnaire and validate each answer.
3. Score answers with the operator's editable rubric and decide qualified/unqualified.
4. Let the operator approve the qualified handoff and notify the assignee with delivery/failure status.
5. Export lead score, answers, consent and handoff status as CSV/JSON with duplicate-event protection.

### Client-showable outcome

The client can trace one WhatsApp conversation from a verified inbound event through fixed questions and an editable score to an operator-approved handoff with delivery status and an exportable lead record. Duplicate webhooks do not create duplicate leads or messages; a failed send remains visible for retry.

### Constraints and assumptions

- One business, one campaign, one WhatsApp number/template set, one operator/assignee and one production environment. No bulk outreach, omnichannel inbox, autonomous deal closing or free-form AI qualification.
- The bot asks only saved questions and scores only the saved rubric. The operator must approve the handoff notification; the bot does not negotiate or close.
- The client supplies Meta onboarding/template approval, rubric weights/threshold, handoff assignee, consent/opt-out wording, export fields and the fallback if WhatsApp access is denied.
- Success means F1–F5 pass, invalid/duplicate inbound events are handled safely, scoring is deterministic, handoff is authorized and export matches the lead record.

## 2. FRD-level behavior

### Roles and permissions

- **Operator:** configures campaign/questions/rubric, reviews leads, approves handoff/notification, retries failed sends and exports leads.
- **Lead/respondent:** interacts only through their own WhatsApp conversation or an approved on-screen fallback; can answer, consent or opt out. Cannot see scoring/rubric/other leads.
- **Worker/service:** verifies webhooks, asks saved questions, computes score, sends operator-approved notifications and records delivery status. Cannot change rubric, approve handoff or export.
- **Anonymous/public:** no access to leads, conversations, configuration or exports.

### F1 — Receive one approved WhatsApp conversation

- **Actor:** Meta/WhatsApp webhook; worker creates/updates the conversation.
- **Input:** verified inbound message/event ID, sender phone, campaign/number mapping, timestamp and text/answer payload.
- **Output:** `Lead` and `Conversation` in `received` state, with consent status and provider thread ID.
- **Validation:** webhook signature over required raw payload, campaign mapping, phone normalization, event freshness and unique provider event ID.
- **Empty state:** no inbound events shows an empty lead list and the approved connection instructions.
- **Error state:** invalid signature, unknown campaign, malformed payload or duplicate event is rejected/deduplicated with sanitized evidence; provider outage does not create fake leads.
- **Permission failure:** unsigned webhooks and cross-campaign event IDs are denied; only operator can configure the campaign.

### F2 — Ask the fixed questionnaire

- **Actor:** worker sends the next saved question; lead answers through WhatsApp.
- **Input:** campaign question version, current conversation state and inbound answer.
- **Output:** saved answer and next question, or completion when all required questions are answered.
- **Validation:** answer type/length/choice limits; question order/version is fixed; opt-out is honored immediately.
- **Empty state:** no active questions is a configuration blocker, not an invented question.
- **Error state:** invalid answer gets a bounded retry prompt and does not advance; send failure leaves the conversation retryable.
- **Permission failure:** lead cannot change questions/rubric or read other conversations; worker cannot add free-form questions.

### F3 — Score with editable rubric

- **Actor:** worker computes; operator edits rubric before use.
- **Input:** saved answers, rubric version, weights and qualification threshold.
- **Output:** deterministic score, `qualified_or_unqualified` status and a score breakdown.
- **Validation:** rubric weights/threshold are numeric and versioned; every scored answer maps to a saved question; missing answers do not silently score as positive.
- **Empty state:** no answers produces no score and no qualification.
- **Error state:** invalid rubric or unmapped answer blocks scoring with a visible configuration error; a rubric change applies only to new/re-scored leads under the approved rule.
- **Permission failure:** lead cannot see/edit rubric; worker cannot edit it; cross-business scoring is denied.

### F4 — Approve handoff and notify assignee

- **Actor:** operator approves; worker sends the approved handoff notification.
- **Input:** qualified lead, assignee, approved notification template/version and answer/score summary.
- **Output:** `Handoff` with status, provider message ID, delivery/failure state and timestamp.
- **Validation:** only qualified leads can be handed off; assignee and template must be approved; notification idempotency key prevents duplicates.
- **Empty state:** no qualified leads shows an empty handoff queue.
- **Error state:** provider denial/timeout/rate limit leaves `handoff_failed` and retryable; no “notified” status without provider evidence.
- **Permission failure:** worker cannot approve handoff; lead cannot trigger or view it; anonymous/cross-business handoff is denied.

### F5 — Export lead record

- **Actor:** operator.
- **Input:** date/campaign/status filters and CSV or JSON export action.
- **Output:** lead ID, campaign, score/rubric version, answers, consent/opt-out, qualification and handoff status, plus an export audit record.
- **Validation:** filters and fields are bounded; only the operator's business is included; formula-like CSV cells are escaped; export is idempotent by export ID.
- **Empty state:** no matching leads produces a true empty export state.
- **Error state:** export failure is visible and retryable and does not alter leads/handoffs.
- **Permission failure:** lead/worker/anonymous and cross-business export are denied.

### State and action rules

`received → qualifying → qualified_or_unqualified → handed_off`

- First valid inbound answer: `received → qualifying`; opt-out moves to `opted_out` and stops sends.
- All required answers and successful scoring: `qualifying → qualified_or_unqualified`; invalid answers keep the conversation in `qualifying`.
- Operator-approved handoff: `qualified_or_unqualified → handed_off` only when qualified; provider failure moves to `handoff_failed` with retry to the approved handoff.
- Unqualified leads are not handed off; they remain exportable with the reason/score.
- Duplicate provider events and notification retries must not create duplicate leads, answers, handoffs or messages.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| LQ-01 | Meta/WhatsApp provider, business number, inbound webhook and sandbox/live eligibility | Client owner + provider | **Open — blocker** | Blocks F1/F2/F4 and M1 |
| LQ-02 | Approved question set/version, answer types, invalid-answer and opt-out behavior | Client sales owner | **Open — blocker** | Blocks F2 |
| LQ-03 | Rubric weights, qualification threshold and re-score policy | Client sales owner | **Open — blocker** | Blocks F3 |
| LQ-04 | Handoff assignee, notification template/approval and delivery/retry semantics | Client sales owner + provider | **Open — blocker** | Blocks F4 |
| LQ-05 | Consent/opt-out wording, retention and CSV/JSON fields | Client owner | **Open — blocker** | Blocks F1/F5 privacy acceptance |
| LQ-06 | Real WhatsApp conversation, approved handoff notification and export are included at ₹33,000 | Studio lead + Client owner | **Resolved for this pilot** | Added to PRD/SCOPE; bulk/omnichannel/autonomous closing remain excluded |
| LQ-07 | Fallback if WhatsApp access is denied | Studio lead + Client owner | **Open — blocker** | Must be written before build; no simulated acceptance |
| LQ-08 | Named acceptance signatory and representative conversation fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| LQ-09 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved provider, rubric, template, consent, fallback and acceptance-owner items must be closed before a development prompt is treated as build-ready.
