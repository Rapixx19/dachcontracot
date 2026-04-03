# Abrechnung — Abrechnung — Invoicing + DATEV + XRechnung
# Phase 4 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/abrechnung/[projectId]/page.tsx
Invoice workflow: Leistungsstand → Entwurf → Freigabe → Versendet → Bezahlt → Überfällig.

Generate Abschlagsrechnung:
- Pull completed gates with aufmass entries (from aufmassEntries + costEntries)
- Calculate invoiceAmountCents from netAreaM2 × EP rates
- Preview as PDF (renders in browser first)
- PM reviews line items, edits if needed
- Approve → POST /api/abrechnung/generate → Module 9 creates invoice document
- Send → SMTP email + WhatsApp to client

Invoice list: all invoices for project with status, amount, sent date, paid date.
Payment tracking: when payment received, mark as paid → triggers cashflow model update.

DATEV export: POST /api/margin/export/datev?projectId=X&month=Y → Module 9 returns EXTF CSV.
XRechnung: for public authority clients → POST /api/abrechnung/xrechnung → ZUGFeRD PDF.

Cannot create Schlussrechnung if datenraum completion <90% (hard gate from file 16).
Cannot create any invoice if CPI <0.85 without PM override + reason logged.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Invoice generated from gate data. PDF preview. DATEV CSV downloads. XRechnung generates for public clients.
