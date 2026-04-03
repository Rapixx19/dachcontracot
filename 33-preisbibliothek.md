# Preisbibliothek — Preisbibliothek — Price Library + Forecast
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/preisbibliothek/page.tsx
Historical price data for all materials across all suppliers and projects.

Data: costEntries WHERE category=material + supplier quotes from Preisanfragen.
Table: material type, supplier, unit, last price, 3-month avg, 6-month avg, trend arrow.
Recharts LineChart: price history per material + Prophet forecast overlay from Module 5.
Alert indicator: if forecast shows >5% rise in 30 days → amber chip on that material row.

Bulk buy calculator (integrates with Module 5 + Module 10):
  Enter: project list, material type → calculates total volume needed across all projects.
  Shows: current price total vs. if ordered now = savings in euros.
  One-click → creates Beschaffungsanforderung for consolidated order.

Import: CSV/Excel upload → parse and insert price data.
Export: filtered view as Excel for steuerberater.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Price history chart renders with forecast overlay. Bulk buy calculator shows savings. CSV import works.
