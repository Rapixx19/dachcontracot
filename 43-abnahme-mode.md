# Abnahme Mode — Abnahme Mode + Digital Signature + Protocol PDF
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/abnahme/[projectId]/page.tsx
The most financially critical screen. VOB/B §12 acceptance.

Walkthrough mode: PM and client walk site together. Grid of all rooms.
Tap room → mark: Abgenommen (green) / Abgenommen mit Mängeln (amber) / Nicht abgenommen (red).
For each defect: tap location on room photo, add annotation text, take photo.
Defect auto-assigned to worker who installed that room (from aufmassEntries.workerId).
Worker gets WhatsApp: "Mangel in Raum X — bitte bis [date] beheben."

Digital signature: client signs on PM's device screen (react-signature-canvas).
Signature stored as base64 in gatePhotos table.

Protocol PDF: POST /api/abnahme/protocol → generates PDF with:
  - All rooms with accept/reject/defect status
  - Defect photos with annotations
  - Client + PM signatures
  - Date and project details
  - Legal notice (Gewährleistungsfrist starts today)
Sent to client via email immediately. Stored in Datenraum.
Gewährleistungsfrist countdown starts → creates entry in gewährleistung table.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Room grid renders. Defect annotation saves. Client signature captures. PDF generates and sends.
