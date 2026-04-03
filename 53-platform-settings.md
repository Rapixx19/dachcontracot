# Platform Settings — Platform Settings Page
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/settings/page.tsx — multiple tabs.

ALLGEMEIN: company legal details (Steuernummer, USt-IdNr, address for invoices).
KI-EINSTELLUNGEN: AI tier selector, Nachtrag confidence threshold (default 60%),
  min margin % alert threshold (default 15%), agent on/off toggles (14 individual toggles).
KOMMUNIKATION: SMTP credentials (host/user/pass), WhatsApp phone number,
  WhatsApp auto-reply template (for Fast Pay, Nachtrag approvals).
TEAM: invite new users, change roles, remove users.
BILLING: current plan, usage this month (Claude tokens + cost), upgrade CTA.
DATENSCHUTZ: link to Datenschutz page, data deletion request form, export my data button.

All saves go to tenants table or users table.
WhatsApp phone number change → re-verify via Meta webhook.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
All settings tabs render. Saves persist to DB. SMTP test button works. Agent toggles update featuresJson.
