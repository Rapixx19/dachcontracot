# Site Photo Diary — Site Photo Diary — Auto-Organised Gallery
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/photos/[projectId]/page.tsx
Every photo from gatePhotos + voiceNotes + bautagebuch auto-organised.

Timeline view: horizontal date scroll. Per day: photos with room, gate, worker, context tags.
Filter: by worker, by room, by gate, by type (reference/completion/progress/regie).
Before/after pairing: system pairs earliest + latest photo per room automatically.

Gallery card: photo thumbnail, room name, worker name, time, QC badge if available.
Click: full-screen viewer with swipe. Download button.

Milestone photos: PM can mark any photo as "Projektmeilenstein" → used in client progress report.
Client report: POST /api/photos/report → generates PDF with milestone photos + dates.
Client view is filtered (no worker tracking photos).

This feeds the bautagebuch entry (photos from that day appear automatically).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Gallery loads with correct tags. Timeline scroll works. Before/after pairs auto-detect. PDF report generates.
