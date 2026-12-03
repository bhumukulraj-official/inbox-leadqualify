# Delivery — LeadQualify Bot

Nothing has been built, deployed, paid or accepted. Update this file when the work actually finishes, then mirror it into the studio seed.

Current description: proposed LeadQualify Bot pilot for Real Estate, EdTech, Coaching

## Delivery gates
| Gate | Evidence | Client approval | Status |
|---|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures | pending |
| M2 — reviewable pilot | Demonstrate F1–F5 and failure handling on staging | Owner reviews artifacts and requests in-scope corrections | pending |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, provider/score/export and restore evidence | Named signatory records final acceptance | pending |

## Go / no-go
- Meta onboarding and template approval are dependencies.
- The bot asks only saved questions, scores only the saved rubric and sends no campaign.
- No handoff is marked sent without provider acceptance; operator approval is required.
- Duplicate provider events and notification retries must not create duplicate leads, answers, handoffs or messages.
- WhatsApp-denied fallback requires a written decision; simulated success is not acceptance evidence.

## Fill in after completion
- Repository URL:
- Deployment URL:
- Acceptance signatory:
- Acceptance date:
- Payments received (amount, date, reference):
- Final delivery file or link:

## Seed files to add when this job is real
- `requests/inbox-leadqualify-req.json` — create, attach the brief, submit
- `quotes/inbox-leadqualify-quote.json` — create and send the quote from the line items above
- `projects/inbox-leadqualify-project.json` — only after the client accepts; the project is created by the quote-accepted event
- Record each installment when money is actually received. Leave milestones pending until that gate is approved.
