# Agent Monitoring — Agent Control Centre
# Phase 2 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/agents/page.tsx

14 agent status cards in 2 rows of 7. Each card:
- Agent number + name
- Pulsing green dot if active, grey if idle, orange if pending
- Actions count today
- Click → agent detail modal (last 20 actions, success rate, on/off toggle)

SSE endpoint app/api/agents/feed/route.ts:
- Streams agentLog entries as they arrive (poll every 3s)
- Initial load: last 50 events
- Format: { type: 'initial'|'new', event/events }

Pending approval panel:
- All agentLog WHERE status=pending
- Grouped by urgency: financial value DESC
- Approve → POST /api/agents/approve → set status=approved, trigger action
- Reject → POST /api/agents/reject → set status=rejected

Statistics row: total today, auto-completed, pending, errors, pending Nachtrag value (sum).

app/api/agents/approve/route.ts:
- Auth check, verify tenantId
- Update agentLog status
- If agentName=nachtrag: trigger Module 8 to generate final letter
- If agentName=billing: trigger Module 9 to generate invoice
- etc.

Agent detail modal: shows last 20 actions, average processingMs, success rate %,
toggle to disable (saves to tenants.featuresJson).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
14 cards render. SSE feed shows new events. Approve/reject updates DB. Modal shows details.
