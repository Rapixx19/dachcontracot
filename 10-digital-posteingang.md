# Digital Posteingang — Digital Posteingang — AI Document Inbox
# Phase 2 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/posteingang/page.tsx

Each project has an email address: p-prj-{projectCode}@inbox.openclaw.io
Documents emailed here are ingested via Postmark inbound webhook.

app/api/webhooks/postmark/route.ts:
- Receive inbound email
- Extract attachments → upload to Supabase Storage
- Call Claude API to classify: Invoice/GAEB/Plan/Contract/Delivery note/Photo/Other
- Insert into inboxItems table with classification + confidence
- Trigger agent_log entry for Agent 08

Page layout:
- Project email address shown per project (copy button)
- Table: document name, sender, received, AI classification (colour badge), confidence%, filed in, action
- Action buttons: Prüfen (open preview), Umordnen (reclassify), ✓ Ablegen
- Filter: All / Unclassified / Invoice / GAEB / Plan / Contract
- New badge on unreviewed items

Classification confidence <70%: show amber "Bitte prüfen" badge.
On Ablegen: move to correct Datenraum folder, update datenraumFolders.completionPct.

Drag-and-drop upload also available (not just email ingest).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Email address shown per project. Upload works. Claude classifies documents. Table filters work.
