# Preisanfragen — Preisanfragen — Supplier Quote Management
# Phase 4 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/preisanfragen/[projectId]/page.tsx
Material list extracted from GAEB LV (positions with material type).
Per row: material type, quantity needed, unit, last purchase price, preferred supplier, status.

Draft email: POST /api/claude/supplier-email → Claude writes German negotiation email.
  Includes: material spec, quantity, delivery timeline, reference to annual order volume.
Edit in textarea. Send via SMTP (POST /api/email/send).

Price received: enter supplier quote → saves to Preisbibliothek (suppliers + price_history table).
  Triggers Module 5 Prophet model update with new data point.

Price comparison: show last 3 quotes for this material type from Preisbibliothek.
Module 5 overlay: Prophet price forecast line on historical price chart.
Alert if quoted price is >5% above forecast: amber warning badge.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Email drafts via Claude. Sending works via SMTP. Prices save to Preisbibliothek. Comparison chart shows.
