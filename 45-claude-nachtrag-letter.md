# Claude Nachtrag Letter — Claude: Nachtrag Legal Letter
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/api/claude/nachtrag-letter/route.ts
Called from Nachtrag Manager approve flow or by Agent 03.

Input: { nachtragId, projectId, tenantId }
Fetch: nachtrag row + project name + client name + legal basis + calculated value + event description.
Anonymise: use client sector label not real name.

Claude API (claude-opus-4-5 — legal precision required):
Prompt: "Du bist ein erfahrener VOB/B Jurist. Schreibe ein formelles Nachtragsschreiben.
  Rechtsgrundlage: {legalBasis}. Betrag: {value}. Sachverhalt: {description}.
  Anforderungen: Anrede, Sachverhaltsbeschreibung, rechtliche Einordnung mit §-Verweisen,
  Bezifferung, Frist (14 Werktage), förmlicher Abschluss. Ton: sachlich-juristisch."

Save result to nachtraege.draftLetterText.
Log to usageLog (claude-opus-4-5 costs more — track per tenant for billing).
Return letter text to client for display in Nachtrag Manager.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Letter generates with correct legal basis. §-references included. Costs logged to usageLog.
