# Claude Bewerbung — Claude: Bewerbungsschreiben + Voice Kalkulation
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/api/claude/bewerbung/route.ts — Application letter for tenders
Input: { tenderId, projectDescription, companyReferences, primaryTrade }
Claude (claude-sonnet-4-5):
  "Schreibe ein formelles Bewerbungsschreiben für eine {trade}-Ausschreibung.
   Auftraggeber: {authority}. Leistung: {description}.
   Unsere Referenzprojekte: {references}.
   Max 1 DIN-A4-Seite. Formeller Geschäftsbrief. Keine Floskeln."
Pre-fill acquisitionCases.applicationLetterText.

app/api/claude/voice-kalkulation/route.ts — UNIQUE FEATURE Thomas cannot do
Thomas requires a GAEB file. We can price from a VOICE NOTE.
Input: { transcript } e.g. "340m² Kautschuk diagonal, Raum 1-8, München, März"
Claude (claude-sonnet-4-5):
  1. Extract: trade, sqm, material type, laying method, rooms, location, timeline
  2. Call Module 6 /aufmass/calculate for material quantities
  3. Call Module 7 /ep/strategies for price suggestions
  4. Generate mini-LV (Leistungsverzeichnis) in JSON
  5. Call Module 5 /ml/predict/margin for margin prediction
Return: structured mini-offer that feeds GAEB Kalkulation screen without needing a .xml file.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Bewerbung generates correct letter. Voice Kalkulation extracts from transcript and returns mini-LV.
