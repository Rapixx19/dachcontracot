# Projektakte — Projektakte — Project Hub with 8 Tabs
# Phase 3 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/projektakte/[id]/page.tsx
8 tabs: Überblick, Gates, Aufmaß, Vertrag, Datenraum, Nachtrag, Finanzen, Team.

Überblick tab:
- Projektgesundheit ring (0-100) calculated from: gates%, datenraum%, finanzen%, aufmass%
- Stage gate pipeline (horizontal scroll)
- Live margin CPI/SPI/Marge cards from Module 9
- DWD weather at site GPS
- KI-Hinweise (latest 3 agentLog entries for this project, with inline approve buttons)

Vertrag tab:
- Contract phase stepper: Kalkulation→Angebot→Entwurf→Freigabe→Aktiv→Nachträge→Schlussrechnung
- Contract volume in euros (formatted from cents)
- Urkalkulation, Nachträge total, Rohertrag calculation
- Cannot advance to Schlussrechnung if datenraum completion <90%

Datenraum tab: see file 16.
All other tabs: delegate to dedicated components.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
All 8 tabs render. Projektgesundheit ring calculates. KI hints show with approve buttons.
