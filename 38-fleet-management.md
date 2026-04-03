# Fleet Management — Fuhrpark — Fleet Management
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/fleet/page.tsx
Vehicle registry. TÜV tracking. Fuel cost per vehicle per project.

KPIs: total vehicles, TÜV alerts (<30 days), fuel cost MTD, vehicles on site.
Table: license plate, type, driver, current site, TÜV date (red if <30 days), insurance expiry, km MTD, fuel MTD, status.

TÜV alert: Agent 05 checks nightly. If TÜV <30 days: agentLog + WhatsApp to owner.
Insurance alert: same pattern, 45 days before expiry.

Fuel cost tracking: manual entry per week → costEntries with category=geraet.
  Allocate fuel cost to project for overhead calculation.

Add vehicle: license plate, type, TÜV date, insurance expiry, purchase/lease date.
Maintenance log: per vehicle, date, work done, cost, workshop.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Table loads. TÜV alert badge appears. Fuel entry creates cost entry. Maintenance log saves.
