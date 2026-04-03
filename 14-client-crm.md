# Client Crm — Client CRM
# Phase 3 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/clients/page.tsx + /clients/[id]/page.tsx
Client list with: name, type (Privat/GU/Öffentlich), project count, avg margin, payment delay, actions.
New client form: all fields including Nachtrag-Akzeptanzrate.
Client detail: project history list, margin trend chart, payment delay history,
  Nachtrag win rate, best EP strategies for this client type (from Module 7).
Claude button: "Verhandlungs-Briefing" → Claude generates a negotiation context summary
  based on project history (POST /api/claude/client-briefing).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Client list loads. Detail shows project history. Margin trend chart renders.
