# Completion Photo Qc — Completion Photo + AI Quality Check + Abnahme
# Phase 9 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
COMPLETION PHOTO:
  Reference photo shown before work starts (full screen). PM annotations overlaid.
  Camera opens with ghost overlay (reference photo at 40% opacity) for alignment.
  Guided alignment: "Move left / Tilt down / Step back" text guides.
  Take photo → upload to Supabase Storage → POST /api/compare → Module 12.
  Shows "KI prüft Qualität... (25s)" spinner.
  
RESULT DISPLAY (worker sees FIRST — before PM):
  Pass (green) or Fail (red) with numbered findings.
  Must-fix items highlighted. Worker can fix before PM sees.
  On pass: gate flagged for PM final approval → WhatsApp to PM.
  On fail: worker sees exactly what to fix. No confrontation.

EMERGENCY SOS:
  Red circle always visible top-right on every screen.
  Slide-to-confirm (prevents pocket activation).
  On confirm: GPS captured → simultaneous push to PM + Florian + Gerald.
  WhatsApp backup in case push fails. Pre-dials 112.

ABNAHME MODE (management role):
  PM + client walk site. Room grid with accept/reject/defect.
  Tap defect location on room photo → annotation.
  Client digital signature on PM's screen (react-native-signature-canvas).
  Abnahmeprotokoll PDF → email to client immediately.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Photo comparison shows QC result. SOS sends simultaneously to all contacts. Abnahme PDF generates.
