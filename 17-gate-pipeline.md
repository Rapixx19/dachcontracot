# Gate Pipeline — Stage Gate Pipeline + Gate Detail
# Phase 3 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Component: components/shared/GatePipeline.tsx
Horizontal scrollable pipeline inside Projektakte → Gates tab.
Gate card: number, name, status colour, date. Arrow between cards.
Status colours: locked=grey, pending=indigo, in_progress=blue, completed=green, failed_qc=red.

Click gate → side panel opens (shadcn Sheet):
- Checklist: Aufmaß submitted?, Photos submitted?, QC passed?, PM approved?
- Photo grid: reference photo + completion photos
- QC result badge (from gatePhotos.qcStatus + qcScorePct)
- "Gate abschließen" button → POST /api/gates/complete
  → creates agentLog entry (Agent 04 billing trigger)
  → updates datenraumFolders.aufmass completion

app/api/gates/complete/route.ts:
- Auth + tenantId
- Update gate status = completed, actualDate = now()
- Create agentLog: { agentName: 'billing', status: 'pending', payload: { gateId, projectId } }
- Update aufmass datenraum folder completion %
- Trigger DWD weather log entry for bautagebuch

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Pipeline renders. Gate status colours correct. Side panel shows detail. Completing gate fires agent.
