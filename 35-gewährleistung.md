# Gewährleistung — Gewährleistung — Warranty Tracker
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/gewährleistung/page.tsx
After Abnahme: Gewährleistungsfrist starts. Default 4 years (VOB/B §13).

List: all completed projects with Abnahme date, Gewährleistung end date, days remaining,
  defect count (from punch list), defects fixed count, status.
Countdown badge: green >180 days, amber 30-180, red <30.

90 days before expiry → Agent 05 creates agentLog → PM gets WhatsApp:
  "Gewährleistung Projekt X endet in 90 Tagen. Abschlussbegehung empfohlen."

Defect tracking: per project, per room, photo evidence, fix date, who fixed.
All defect fixes documented with photos for liability protection.

Abnahmeprotokoll view: the signed protocol from Abnahme mode (file 43).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Projects list with countdowns. Alert fires at 90 days. Defect tracking works. Photo evidence viewable.
