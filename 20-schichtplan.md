# Schichtplan — Schichtplan — Team Scheduling
# Phase 3 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/schichtplan/[projectId]/page.tsx
Weekly grid: rows = workers, columns = Mon-Fri.
Each cell: project assignment (colour-coded by project). Drag to reassign.
Quality score sparkline per worker row from Module 5 Model 4.
ML recommendation badge: "KI empfiehlt dieses Team" based on trade + quality scores.

Assign worker to slot → creates DB record → (Phase 2: fires Expo push to worker's phone).
Worker availability: integrate with check-in data to show who is already committed elsewhere.

Soll/Ist tab: planned hours vs actual hours from bautagebuch crew count.
ArbZG check: if worker exceeds 10h in any day → amber warning badge.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Grid renders. Drag assignment works. ML recommendation shows. Soll/Ist comparison visible.
