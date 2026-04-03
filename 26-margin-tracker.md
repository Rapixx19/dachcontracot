# Margin Tracker — Live Margin Tracker — EVM Charts
# Phase 4 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/margin/[projectId]/page.tsx
This screen is alive. Every cost entry immediately updates all charts.

KPI row: CPI (Kosteneffizienz), SPI (Termineffizienz), Istkosten, Bayesian-Marge.
CPI <0.90: red alert badge + WhatsApp to PM triggered automatically.

EKT donut chart: Lohn/Material/Gerät/NU/Sonstiges breakdown from costEntries.
Recharts BarChart: planned vs actual cost per gate.
Bayesian projection line: posterior mean ± 1 sigma from Module 9 /ml/bayesian-update.
CPI trend line: how CPI evolved gate by gate.

Cost entry form: category dropdown, amount (converts cents on submit), description, gate selector.
POST /api/margin/cost-entry → Module 9 → returns updated metrics → SWR revalidation.

Gate-by-gate breakdown table: gate name, planned cost, actual cost, CPI per gate, status.

Hourly check via Vercel Cron: if CPI <0.90 at 25%+ completion → create agentLog (Agent 11 alert).

DATEV export button at bottom.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Cost entries update charts immediately. CPI alert fires at threshold. Gate breakdown table accurate.
