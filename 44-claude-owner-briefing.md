# Claude Owner Briefing — Claude: Monday Owner Briefing
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Vercel Cron: every Monday 07:30 → app/api/cron/owner-brief/route.ts

Collect for each tenant with aiTier>=2:
- All projects: status, CPI, margin, pending Nachträge
- Week's cashflow: invoiced vs paid
- Top 3 risks (from agentLog WHERE eventType=alert, last 7 days)
- New tenders matching profile (from acquisitionCases, last 7 days)

Anonymise: replace client names with sector labels.

Claude API (claude-sonnet-4-5): 3-4 paragraph German narrative.
Prompt: "Du bist der CFO eines Bauunternehmens. Schreibe eine prägnante Montags-Lagebesprechung...
  Daten: {anonymisedJSON}. Max 4 Absätze. Direkt, professionell, keine Floskeln."

Send via WhatsApp (lib/whatsapp.ts sendText).
Store in agentLog: { agentName: 'owner-intel', eventType: 'weekly-briefing', status: 'auto' }.
Display in Mission Control dashboard as a card with timestamp.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Cron fires Monday. Claude generates German narrative. WhatsApp sends. agentLog records it.
