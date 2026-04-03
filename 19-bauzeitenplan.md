# Bauzeitenplan — Bauzeitenplan — Gantt Chart
# Phase 3 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/bauzeitenplan/[projectId]/page.tsx
Recharts-based Gantt. Rows = gates + sub-phases. Columns = calendar weeks.
Planned bar (blue) + actual progress overlay (green or red if behind).
Critical path highlighted in red border.

ML delay risk badge per gate: from Module 5 Model 2 /ml/predict/delay.
DWD weather overlay: fetch next 4 weeks forecast. Mark weeks with frost/rain risk with amber flag.

Create plan from scratch: 3-step wizard (Plan erstellen → Arbeitspakete → Gewerke zuweisen).
Template library: Rohbau-Standard, Ausbau-Standard, Bodenbelag-Standard.

Integration: gates table is the source of truth.
Changes to Bauzeitenplan update gate.plannedDate in DB.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Gantt renders all gates. Delay risk badges show from ML. Weather flags appear. Template creates plan.
