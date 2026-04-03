# Mission Control — Mission Control Dashboard
# Phase 2 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/page.tsx — the most important screen.
PHILOSOPHY: Replaces "dashboard". Thomas has empty KPIs. We have a proactive inbox.
The system surfaces what needs attention. Users approve/adjust, never hunt.

LAYOUT — 3 columns:
Left (wider): Proactive Inbox — agentLog WHERE status=pending, ordered by estimatedValueCents DESC.
  Each item: agent badge, title, description, value, approve/reject buttons.
  One-click approve → POST /api/agents/approve → updates status, triggers action.
  One-click reject → POST /api/agents/reject → updates status.
  Empty state: "Das System hat heute alles automatisch erledigt." (not "no data")

Center: Live portfolio — project cards with progress bars, margin colours, CPI badges.
  Below: 30-day cashflow P10/P50/P90 from Module 5 /ml/predict/cashflow.

Right: System activity feed — agentLog last 20 entries via SSE.
  Below: Scheduled upcoming agent actions (next 3 auto-fires).

KPI ROW at top: Aktive Projekte, Portfolio-Volumen, Ø Marge (with KI prediction), Nachtragspotenzial.
Each KPI has: current value, trend arrow, AI forecast from Module 5.

DATA: Drizzle query projects + agentLog + Supabase (pending items).
Refresh: SWR 30s for KPIs, SSE for agent feed.
The dashboard should feel ALIVE even when nothing requires attention.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Proactive inbox shows pending items. One-click approve works. Agent feed streams live.
