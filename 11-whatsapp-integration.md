# Whatsapp Integration — WhatsApp Meta Cloud API Integration
# Phase 2 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
lib/whatsapp.ts — wrapper for Meta Cloud API.

Functions:
sendText(to: string, message: string): sends plain text to WhatsApp number
sendButtons(to: string, body: string, buttons: [{id, title}]): sends interactive message
sendApprovalRequest(to: string, agentLogId: string, summary: string, value: string):
  sends message with "Freigeben" and "Ablehnen" buttons

app/api/webhooks/whatsapp/route.ts:
- Verify Meta webhook (X-Hub-Signature-256 header)
- Handle button_reply: if button_id matches agentLogId → approve/reject action
- This enables PM to approve Nachtrag letters, invoices, material orders from WhatsApp

Used by all 14 agents for human-in-the-loop approvals.
Gerald (owner) gets Monday briefing at 07:30 via this integration.

Required env vars: META_WHATSAPP_TOKEN, META_PHONE_NUMBER_ID, META_APP_SECRET
Set up webhook URL in Meta developer console: /api/webhooks/whatsapp

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Test message sends to WhatsApp. Button reply triggers correct action in DB.
