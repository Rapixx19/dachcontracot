# Aufmass Form — Aufmaß Entry Form — 12 Trades
# Phase 4 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/aufmass/[projectId]/page.tsx
Trade-aware measurement form. Different fields per trade (see .cursorrules note on trade calculations).

Trade selector: 12 trades (Bodenleger, Estrich, Fliesen, Putzer, Maler, Trockenbau,
  Dachdecker, Maurer, Betonbauer, Zimmermann, Tiefbau, Fassade/WDVS).

Common fields: room name, gate selector.
Flooring adds: length, width, openings[], laying method, material type.
Roofing adds: plan area, pitch degrees (for cos() calculation).
Masonry adds: wall height, opening count, stone format.
Plastering adds: interior/exterior toggle (different DIN deduction rules).

On submit → POST /api/calc/aufmass → Module 6 → returns:
netAreaM2, orderQtyM2, wasteFactor, sockelleistenLm, gaebOz.

Result display: net m², order quantity with waste factor shown, Sockelleisten lm,
  roll optimisation suggestion (from Module 10 /waste/optimise if flooring).
Confirm → save to aufmassEntries table → update datenraum folder %.

List view: all Aufmaß entries for this project, sortable by gate/date/room.
Total m² per gate. Export as REB DA 11/12 format (from Module 6).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Trade selector changes form fields. Module 6 calculates correctly. Results save to DB. Datenraum updates.
