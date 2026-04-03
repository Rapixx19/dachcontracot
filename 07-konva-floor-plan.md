# Konva Floor Plan — Konva Floor Plan Canvas Component
# Phase 1 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Install: npm install react-konva konva

Create components/shared/FloorPlanCanvas.tsx:
A reusable room map using react-konva. Rooms = coloured Rect elements per gate status.
Status colours: locked=#F1F5F9, pending=#E0E7FF, in_progress=#DBEAFE,
  completed=#DCFCE7, failed_qc=#FEE2E2
Each room shows: name, sqm, gate number.
Click room → onRoomClick(room) callback.
Responsive: canvas resizes to container via ResizeObserver.
Fallback if no floor plan data: grid layout auto-generated from room list.

Used in:
- Projektakte → Overview tab (room status at a glance)
- Agent monitoring → site map (worker locations per room)
- Management live view

Props: rooms[], onRoomClick, width, height, readOnly.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Canvas renders rooms with correct status colours. Click fires callback. Responsive.
