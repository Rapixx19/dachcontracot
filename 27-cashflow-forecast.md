# Cashflow Forecast — Portfolio Cashflow Forecast
# Phase 4 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/controlling/cashflow/page.tsx

Recharts AreaChart with 3 stacked areas: P10 (red), P50 (navy), P90 (green).
90-day horizon. Weekly gridlines. Today marker.
Data from Module 5 /ml/predict/cashflow: { day30: {p10,p50,p90}, day60:..., day90:... }

Monthly summary table below chart:
Month | Expected invoices | Expected payments | Net cashflow | Probability positive
Data: combine gate planned dates × invoiceAmountCents with client payment delay history.

Assumptions panel: client payment delays per client, outstanding NU payments.
Update button: rerun forecast with latest gate completion dates.

Also shown in: Mission Control dashboard (simplified 3-number version).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Area chart renders 3 bands. Monthly table correct. Module 5 data feeds chart.
