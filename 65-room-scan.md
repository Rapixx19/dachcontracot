# Room Scan — Room Scan — AR Quick Scan + Precise Manual Entry
# Phase 9 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
TWO MODES accessible from Scan tab.

MODE 1 — AR QUICK SCAN (±5-10cm):
  ViroReact or @react-three/fiber for AR plane detection.
  Worker walks room perimeter → AR detects wall planes → polygon forms.
  Shoelace formula for area: A = 0.5 × |Σ(xi × y_{i+1} − x_{i+1} × yi)|
  Door openings detected: tap to set width. DIN 18365 deduction applied automatically.
  LiDAR detection: if iPhone 12 Pro+ → label "LiDAR-Scan ±2cm" else "AR-Scan ±10cm".
  Always fall back gracefully to Mode 2 if AR unavailable or fails.
  Label: "Schnellschätzung — nicht für Rechnung" (not billable without precise mode).

MODE 2 — PRECISE MANUAL ENTRY (billing quality):
  Trade selector → form changes per trade (see file 22 for fields).
  Flooring: L × W → openings (auto-applies DIN 18365 deduction rules) → laying method.
  Roofing: plan area + pitch → calculates actual sloped area (÷ cos(pitch)).
  Instant result: net m², order qty, waste factor, Sockelleisten.
  Label: "Aufmaß-Qualität — für Rechnungsstellung geeignet."

Both modes: one-tap submit → POST /api/aufmass/create → saves to aufmassEntries.
Result shows Module 10 roll optimisation suggestion if flooring trade.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
AR scan detects room polygon. Precise entry applies DIN formulas. Both modes submit to DB.
