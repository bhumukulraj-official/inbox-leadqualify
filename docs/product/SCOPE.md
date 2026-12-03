# Scope and commercial plan — LeadQualify Bot

**Proposed bounded pilot, pending client acceptance.** Price: **₹33,000**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** One approved WhatsApp sandbox/live inbound conversation with verified webhook, campaign mapping and duplicate-event protection.
2. **F2:** Fixed, versioned qualification questionnaire with answer validation and opt-out handling.
3. **F3:** Editable, versioned scoring rubric and qualification threshold with a score breakdown.
4. **F4:** Operator-approved qualified handoff and assignee notification with provider delivery/failure status and safe retry.
5. **F5:** CSV/JSON lead export with score/rubric version, answers, consent/opt-out and handoff status, plus export audit.

One business, one campaign, one WhatsApp number/template set, one operator/assignee and one production environment. The client preview may use seeded provider fixtures, but acceptance requires the approved provider path or a written fallback.

## Explicitly excluded / later phase

Bulk outreach, omnichannel inbox, autonomous deal closing, free-form AI qualification and campaign sending. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹6,600 |
| Implement the approved pilot workflow | ₹18,150 |
| Acceptance tests and defect corrections | ₹4,950 |
| Deployment instructions and handover | ₹3,300 |
| **Total** | **₹33,000** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Meta/webhook/mode, questions, rubric/threshold, handoff template/assignee, consent and export fields confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F5 demonstrated on staging with denied provider, invalid answer, duplicate webhook, failed handoff and unauthorized export evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and sanitized provider/score/export records | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹16,500 on accepted quote/agreement; 50% ₹16,500 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms Meta access and samples. Estimate duration after M1. Bulk campaigns, extra channels/numbers, autonomous conversation logic or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- The bot asks only saved questions, scores only the saved rubric and sends no campaign.
- No handoff notification is marked sent without provider acceptance evidence; operator approval is required.
- Duplicate provider events and notification retries must not create duplicate leads, answers, handoffs or messages.
- If WhatsApp access is denied, stop and obtain a written fallback or re-quote; do not substitute simulated success.
