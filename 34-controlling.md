# Controlling — Controlling Dashboard
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/controlling/page.tsx
Management KPI view. Gerald's screen.

KPIs with KI forecasts: Umsatz YTD (+ annual projection from Module 5), EBITDA estimate,
  Days Sales Outstanding, Win-Rate, Ø Projekt-Marge, Nachträge accepted %.

Recharts charts:
- Revenue vs Cost per month (grouped bar) — last 6 months
- Margin by trade type (horizontal bar) — shows which trade is most profitable
- Win rate by client type (Privat/GU/Öffentlich)
- Portfolio cashflow P10/P50/P90 (from file 27, embedded)

Performance table: PMs ranked by Ø margin, win rate, project count.
Best/worst projects YTD with one-click to Projektakte.

Export: CSV + Excel for steuerberater. DATEV EXTF from Module 9.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
All charts render. PM ranking table correct. Export downloads correct data.
