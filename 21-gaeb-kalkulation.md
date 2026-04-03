# Gaeb Kalkulation — GAEB Upload + Kalkulation Interface — THE DEMO
# Phase 4 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/gaeb/page.tsx — the most important commercial screen.
This is the screen that wins the first client. Upload a GAEB file → priced offer in 5 minutes.
Thomas cannot do this. Lovable cannot do this. We can.

UPLOAD ZONE: drag-and-drop + click. Accept .xml (X81) and .d83 files.
On upload → POST /api/gaeb/process → Module 1.
While processing: spinner + progress polling /api/gaeb/status/{jobId} every 2s.
Processing time: 3-5 minutes for real GAEB. Show animated progress.

RESULT TABLE (after processing):
Columns: OZ, Leistungsbeschreibung, Menge, Einheit, KI-EP (purple "ML" badge), Ihr EP (editable input), GP (= Menge × EP, recalculates live on input change), Deviation from KI (green/amber/red).
Row hover: show similar historical positions (tooltip from pgvector search).
Bottom: Netto gesamt, MwSt 19%, Brutto gesamt.
Right panel: Win-Rate % (from Module 7), Margin % (from Module 5), 3 pricing strategies (from Module 7 /ep/strategies).

ACTIONS: Export Excel, Export PDF, Approve + X84 senden.
Approve → update gaebJobs.status=approved → agent creates WhatsApp notification to client.

Save project association: after pricing, link gaebJob to project.
Preisbibliothek update: after win/loss result, POST /api/ep/outcome to update Module 7 model.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
GAEB file uploads. Module 1 prices positions. Table renders with editable EPs. Export works.
