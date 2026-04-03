# Nachtrag Manager — Nachtrag Kanban Manager
# Phase 4 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/nachtrag/page.tsx — cross-project + per-project view.

Kanban board: Entwurf | Eingereicht | Verhandlung | Beauftragt | Abgelehnt.
Cards: type badge (§2/§4/§6), estimated value (from cents), deadline countdown,
  AI confidence %, project name.

Card click → full detail panel:
- Trigger signal (voice note text or flag description)
- VOB/B legal basis explanation
- Calculated value breakdown (labour, equipment, overhead)
- Draft letter (from Module 8 or Claude API) in editable textarea
- Approve button → POST /api/nachtrag/approve → sends letter via email + WhatsApp + agentLog
- Edit → save updated letter text

Auto-detection display: when Agent 03 detects a potential Nachtrag, it appears as
  a new card in Entwurf with status=pending. PM reviews, not creates from scratch.

Global Nachtrag overview (cross-project): total pending value, total accepted YTD,
  acceptance rate per client type.

app/api/nachtrag/detect/route.ts: calls Module 8 /nachtrag/detect on demand (can also be triggered by agent).
app/api/nachtrag/approve/route.ts: sends email + WhatsApp, updates status, creates audit event.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Kanban renders. Cards draggable. Approve sends via email+WhatsApp. Global view shows cross-project totals.
