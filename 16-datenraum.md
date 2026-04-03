# Datenraum — Datenraum-Vollständigkeit Tracker
# Phase 3 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Component: components/shared/DatenraumTracker.tsx
Used in Projektakte → Datenraum tab.

10 folders — each shows: icon (coloured by status), name, progress bar, percentage, critical badge.
Folder keys and threshold for "complete":
  kalkulation_angebot (GAEB file + offer PDF = 100%)
  vertrag_vhp (signed contract = 100%)
  versicherungen (Bauleistungsversicherung = 100%)
  ausfuehrungsunterlagen (floor plans = 80%)
  aufmass (all gates aufmass entries = per gate %)
  nachtraege (all nachtraege with signed agreements = %)
  lieferscheine (delivery notes uploaded = %)
  subunternehmer (NU contracts = %)
  abnahme (Abnahmeprotokoll = 100%)
  rechnung_schlussrechnung (final invoice = 100%)

Auto-calculation: query gatePhotos, aufmassEntries, inboxItems, nachtraege per project.
Update datenraumFolders table after each file upload or status change.

Hard gate: if datenraumFolders WHERE projectId AND critical AND completionPct<100 exists →
  disable "Schlussrechnung erstellen" button in Abrechnung screen with tooltip explaining why.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
10 folders display with correct percentages. Critical badge appears on 0% folders. Hard gate works.
