# Project List — Project List + New Project Modal
# Phase 3 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/projects/page.tsx
List all projects with status badges. Filter tabs: All/Active/Planning/Completed.
Sort by: date, value, margin, status. Search bar.
New project modal: name, client dropdown, trade type, building type, sqm, contractValueCents,
  plannedStart, plannedEnd, siteAddress (geocoded to lat/lng via nominatim).
Row shows: name, client, trade, contract value (formatted from cents), gates progress bar,
  margin % (green/amber/red), CPI badge, ML delay risk %, status pill.
Click row → navigate to /projektakte/[id].
Inline ML prediction: each project row shows delay risk % from Module 5 Model 2.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Projects list renders. New project creates DB row. Filter/sort/search works. Navigation works.
