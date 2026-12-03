# Architecture — LeadQualify Bot

Status: proposed minimal design for the ₹33,000 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with server-side domain modules and a small provider worker.** Modules: operator identity/campaign configuration → verified WhatsApp webhook → lead/conversation → fixed questionnaire → rubric scoring → operator handoff approval → queued notification/status → CSV/JSON export → audit/error handling. Every mutation passes server-side validation and business-scope authorization.

Data flow: verified inbound event → deduplicated lead/conversation → saved answer → deterministic score → operator-approved handoff → idempotent outbound job → provider status → export. Provider work is queued with bounded retries; scoring is synchronous. A failed provider action leaves visible retryable state and never false success.

## Conceptual data model and access

- `Campaign(id,businessId,name,providerNumber,questionVersionId,rubricVersionId,status)` — Operator read/write; Worker read.
- `Question(id,campaignId,version,order,type,prompt,choices,required)` — Operator read/write; Worker read; Lead sees only the current prompt through the provider.
- `RubricVersion(id,campaignId,version,weights,threshold,createdBy,createdAt)` — Operator read/write; Worker read; Lead no access.
- `Lead(id,businessId,campaignId,phone,providerThreadId,consentStatus,status,score,rubricVersionId)` — Operator read; Worker create/update; Lead only own provider conversation.
- `Conversation(id,leadId,state,currentQuestionId,lastMessageAt)` — Operator read; Worker create/update.
- `Answer(id,leadId,questionId,questionVersion,value,createdAt)` — Operator read; Worker create; Lead create through provider. Unique lead + question + version prevents duplicates.
- `Handoff(id,leadId,assignedTo,templateVersion,idempotencyKey,providerMessageId,status,attempts,sanitizedError)` — Operator read/approve/retry; Worker create/update. Unique idempotency key.
- `ProviderEvent(id,businessId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `ExportBatch(id,businessId,filters,format,status,rowCount,checksum,createdBy)` — Operator read/create; Worker render/update.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Operator read; service append. Redact tokens and message payloads.

All entities carry stable IDs, business scope and created/updated timestamps. Foreign keys prevent cross-campaign/lead relationships. Question/rubric versions are stored with answers/scores/exports. Exact indexes/retention are implemented after LQ-01 to LQ-05 close.

## State flow and invariants

`received → qualifying → qualified_or_unqualified → handed_off`

- First valid inbound answer: `received → qualifying`; opt-out moves to `opted_out` and stops sends.
- All required answers and successful scoring: `qualifying → qualified_or_unqualified`; invalid answers remain `qualifying`.
- Operator-approved qualified handoff: `qualified_or_unqualified → handed_off`; provider failure moves to `handoff_failed` with retry to the approved handoff.
- Unqualified leads are not handed off; they remain exportable with score/reason.
- Duplicate provider events and notification retries cannot create duplicate leads, answers, handoffs or messages.

Reject actions that do not apply to the current state and use version/transaction guards on competing mutations. A failed provider action preserves retryable state and visible evidence. No preview or export approves a handoff.

## Security and privacy model

- Single-business scope. Every campaign, lead, answer, score, handoff and export query checks business ownership; no public lead dashboard.
- Use maintained operator auth with secure sessions. Leads are identified only by verified provider thread/phone mapping; worker has least privilege and cannot approve/change rubric.
- Verify webhook signatures over the required raw payload, reject stale/replayed events when supported, and persist before acknowledging. Rate-limit public entry points.
- Store secrets server-side; encrypt long-lived provider tokens and rotate at handover. Validate phone, answer types/lengths and export filters; escape CSV formula prefixes.
- Honor consent/opt-out and retention. Use synthetic leads until the client approves production data, provider terms and backup. Logs/exports redact tokens and unapproved personal fields.

## Product-specific safety / design decisions

- The bot asks only saved questions, scores only the saved rubric and sends no campaign.
- No handoff is marked sent without provider acceptance; operator approval is required.
- Duplicate provider events and notification retries are idempotent.
- Provider-denied fallback requires a written decision; simulated success is not acceptance evidence.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
