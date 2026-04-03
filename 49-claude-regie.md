# Claude Regie — Claude: Regie Extract + Bautagebuch Summary
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/api/claude/regie-extract/route.ts
Falls back if Module 11 unavailable.
Input: { transcript } e.g. "Zwei Facharbeiter 4 Stunden Estrich schleifen, 2 Säcke Ausgleichsmasse"
Claude extracts: workers (type + count + hours), materials (name + qty + unit).
Return structured JSON. Module 11 then prices it from SOKA-Bau rates.

app/api/claude/bautagebuch-summary/route.ts
Called by bautagebuch auto-generation (file 18).
Input: { gateCompletions, voiceNotes, weatherJson, crewCount, projectName }
Claude (claude-haiku-4-5 — low cost, runs daily):
  "Schreibe 2 Sätze Bautagesbericht (Deutsch, sachlich).
   Abgeschlossen: {completions}. Vorfälle: {incidents}."
Return: summary text stored in bautagebuch.workCompleted.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Regie extracts workers and materials from German transcript. Bautagebuch summary generates correctly.
