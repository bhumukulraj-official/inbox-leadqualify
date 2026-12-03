# Integration contract — WhatsApp conversation and handoff (LeadQualify-Bot)

Status: **proposed; Meta/WhatsApp provider, number, template and sandbox/live approval not yet confirmed**. Owner: Client owner + Studio lead. Close the provider decisions in `PILOT_SPEC.md` before build.

| Item | Contract |
|---|---|
| Provider / direction | One approved WhatsApp provider; inbound lead answers/webhook to the app and outbound fixed-questionnaire/handoff messages. No bulk campaign or autonomous open-ended bot. |
| Sandbox vs live | Provider sandbox/test recipient first; live only after business number, template and client approval. |
| Credentials / scopes | Server-side token/secret reference with minimum messaging/webhook scopes; rotate at handover. |
| Webhook/callback | Verify inbound webhook signature over the required raw payload, validate account/number and persist before acknowledging. Delivery callbacks use provider message ID. |
| Idempotency | Unique provider event/message ID for inbound; unique lead + questionnaire/template version for outbound. Replay cannot create a second answer, lead, handoff or message. |
| Failure / timeout | Denied permission/template, invalid answer, timeout or rate limit leaves visible retry/blocked state and no false sent/delivered status. |
| Retry | Bounded backoff for transient failures; permanent failures stop for operator review. Manual retry reuses the same event/message keys. |
| Consent / handoff | Send only under the approved consent/opt-out and handoff rule; operator-approved handoff notification is required and unauthorized handoff is denied. |
| Data limits | Store only approved lead answers, score, consent and handoff fields; logs/exports exclude provider secrets and unnecessary phone data. |
