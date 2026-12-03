# Architecture Decision Records — LeadQualify Bot

These records cover the ₹33,000 bounded pilot for one business, one WhatsApp campaign and one operator/assignee.

## ADR-001 — Next.js full-stack application with a provider worker

- **Status:** Accepted
- **Context:** The pilot needs an operator configuration/lead view plus reliable inbound WhatsApp webhook and outbound handoff handling. It does not need an omnichannel inbox or an AI agent.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a small worker path for provider events/outbound messages. Keep campaign questions, rubric, scoring, handoff and export in one codebase. Use server-side validation and business-scope authorization for every mutation.
- **Consequences:** One deployment keeps the pilot bounded. The client must approve hosting that supports webhook raw bodies and worker duration. Bulk campaigns, additional channels or autonomous conversation logic require a new ADR and scope/price review.

## ADR-002 — PostgreSQL for leads, answers, rubric versions and handoffs

- **Status:** Accepted
- **Context:** Inbound events can repeat and handoff sends can time out. Leads, answers, scores and consent need a consistent, exportable record.
- **Decision:** Use PostgreSQL for `Campaign`, `Question`, `RubricVersion`, `Lead`, `Conversation`, `Answer`, `Score`, `Handoff`, `ProviderEvent`, `ExportBatch` and `AuditEntry`. Enforce unique provider event IDs and notification idempotency keys. Store rubric/question versions with the score and export so results can be explained.
- **Consequences:** Duplicate events and sends can be prevented with constraints and idempotent handlers. The client must approve retention/consent and export fields. Exact indexes and retention are set after LQ-01 to LQ-05 close.

## ADR-003 — Operator, lead and worker authorization

- **Status:** Accepted
- **Context:** The lead must not see scoring or other leads, while the operator controls rubric and handoff. Provider callbacks are machine traffic, not operator sessions.
- **Decision:** Use maintained operator authentication with secure sessions and business-scoped authorization. Identify a lead only by the verified provider thread/phone mapping; do not expose a public lead dashboard. Verify webhook signatures over the raw payload and use a least-privileged worker. Require operator approval before handoff notification; worker cannot approve or change rubric.
- **Consequences:** No public lead account or anonymous lead list is built. The client must own operator offboarding, provider secrets and consent/opt-out handling. A multi-agent sales console or customer portal needs a new ADR.

## ADR-004 — Verified webhooks and queued, idempotent outbound messages

- **Status:** Accepted
- **Context:** Meta can retry inbound events, and an outbound handoff can be accepted before a timeout. The pilot must not duplicate leads/answers or claim notification without provider evidence.
- **Decision:** Persist verified provider events before acknowledging, deduplicate by provider event ID, and process outbound questions/handoff notifications through a small PostgreSQL-backed job table with bounded exponential backoff. Use idempotency keys based on conversation + question version and handoff + template version. Compute scores synchronously from saved answers/rubric. Generate CSV/JSON exports synchronously for the approved campaign volume.
- **Consequences:** Provider outages leave visible queued/failed work rather than false success. The operator reviews permanent failures. Higher volume, bulk outreach or additional channels require new scope, provider approval and capacity review.
