# Deployment, integrations and operations — LeadQualify Bot

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, WhatsApp/Meta account, database or production URL exists yet. Runtime: one Next.js full-stack application with one WhatsApp provider integration, a bounded provider worker and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and raw-body webhook support, one PostgreSQL database and private lead-export storage.
- One approved WhatsApp/Meta provider, business number, inbound webhook and sandbox/live eligibility (LQ-01), one approved question set/version (LQ-02), one rubric/threshold (LQ-03) and one handoff assignee/notification template (LQ-04).
- Client owner/sales owner supplies invalid-answer/opt-out behavior, consent/retention and CSV/JSON fields (LQ-05), the written fallback if WhatsApp access is denied (LQ-07), representative conversation fixtures and acceptance signatory.
- The client pays WhatsApp/Meta, hosting and message fees directly. No bulk/omnichannel/autonomous-closing account is required. Simulated provider success is not acceptable.

## Provider-specific readiness

Close LQ-01 to LQ-05 and LQ-07 before activation. Verify `../architecture/INTEGRATION_CONTRACT_WHATSAPP.md` in sandbox/test mode: inbound webhook signature, fixed questions, opt-out, operator-approved handoff notification, delivery status and duplicate event handling. A provider denial must follow the written fallback/re-scope, not a simulated conversation or handoff.

## Environment separation

Use separate synthetic development, staging and production campaigns, databases, WhatsApp senders and export prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET` — application origin, PostgreSQL and operator session.
- `WHATSAPP_PROVIDER`, `WHATSAPP_API_BASE_URL`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_WEBHOOK_SECRET`, `WHATSAPP_TEMPLATE_NAME`, `WHATSAPP_TEMPLATE_LANGUAGE` — approved conversation/handoff path.
- `QUESTION_SET_VERSION`, `ANSWER_VALIDATION_RULE`, `OPT_OUT_KEYWORDS` — fixed questionnaire and consent behavior.
- `RUBRIC_VERSION`, `QUALIFICATION_THRESHOLD`, `RESCORE_POLICY` — deterministic scoring.
- `HANDOFF_ASSIGNEE`, `HANDOFF_TEMPLATE_VERSION`, `HANDOFF_APPROVAL_REQUIRED=true`, `PROVIDER_MAX_ATTEMPTS` — approved handoff.
- `EXPORT_FIELDS`, `EXPORT_FORMATS=csv,json`, `EXPORT_STORAGE_DIR` or `EXPORT_BUCKET`, `LEAD_RETENTION_DAYS`, `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — private export, retention and sanitized logging.

Never commit lead answers/contact data, WhatsApp tokens, webhook secrets or session secrets. Use synthetic leads until production consent/retention is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private export storage. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS and start the proposed provider worker with `npm run worker`. Configure the WhatsApp sandbox webhook with raw-body signature verification. Run F1–F5 smoke and failure cases: denied Meta access, invalid answer, duplicate webhook, failed send and unauthorized handoff.
4. Verify one real sandbox conversation, fixed question/version, deterministic score breakdown, operator-approved handoff notification/status and CSV/JSON export. Replay inbound/outbound events and confirm no duplicate lead, handoff or message; confirm opt-out suppresses future sends.
5. Deploy production only after provider approval and client sign-off. Record version, migration, question/rubric/template versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client owner/sales owner owns lead/consent retention and the client technical contact owns database/export backups and provider account recovery. Proposed baseline until LQ-05/LQ-08 close: daily encrypted PostgreSQL and private-export backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Conversation/answer/score/consent/handoff/export retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe WhatsApp auth/webhook failures, invalid answers/opt-outs, scoring errors, handoff send failures/old jobs, export failures, database health and backup age. Alert through one client-approved channel without lead answers/contact payloads or secrets. Track WhatsApp/hosting usage against the approved cap and pause sends on repeated permanent failure or budget exhaustion.

## Minimal incident runbook

- **WhatsApp outage/expired token:** pause sends, preserve queued conversations/handoffs, rotate/re-authorize and replay idempotently; verify no duplicate messages/leads.
- **Incorrect question/rubric/score:** pause handoff/export, preserve question/rubric versions, obtain sales-owner correction and identify affected leads; never silently re-score without the approved policy.
- **Lead/consent exposure:** revoke affected sessions/exports/tokens, stop public sharing, preserve sanitized evidence and notify the client owner under the approved response process.
- **Bad deploy/migration:** stop worker/writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
