# Cost — LeadQualify Bot

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹33,000
- Total in paise for payment APIs: 3300000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹6,600 | 660000 |
| Implement the approved pilot workflow | ₹18,150 | 1815000 |
| Acceptance tests and defect corrections | ₹4,950 | 495000 |
| Deployment instructions and handover | ₹3,300 | 330000 |
| **Total** | **₹33,000** | **3300000** |

## Payment schedule
- Advance, on accepted quote: ₹16,500 (1650000 paise)
- Final, on the agreed review gate: ₹16,500 (1650000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Bulk outreach, omnichannel inbox, autonomous deal closing. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| LQ-01 WhatsApp provider/number/webhook/sandbox-live eligibility | Client owner + provider | Open — blocker | M1; blocks conversation/handoff |
| LQ-02 question set/version/answer types/invalid/opt-out | Client sales owner | Open — blocker | M1; blocks questionnaire |
| LQ-03 rubric weights/threshold/re-score policy | Client sales owner | Open — blocker | M1; blocks scoring |
| LQ-04 handoff assignee/template/approval/delivery/retry | Client sales owner + provider | Open — blocker | M1; blocks handoff |
| LQ-05 consent/opt-out/retention/CSV-JSON fields | Client owner | Open — blocker | M1/M2; blocks privacy/export |
| LQ-07 provider-denied fallback | Studio lead + Client owner | Open — blocker | Before build; no simulated acceptance |
| LQ-08 acceptance signatory and conversation fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| LQ-06 real WhatsApp conversation, approved handoff notification and export included at ₹33,000 | Studio lead + Client owner | Resolved for this pilot | Added to PRD/SCOPE; bulk/omnichannel/autonomous closing remain excluded |
| LQ-09 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
