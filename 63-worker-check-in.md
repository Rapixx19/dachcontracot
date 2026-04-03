# Worker Check In — Worker Check-In + Morning Brief + Check-Out
# Phase 9 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Three core daily actions. Each takes 3 taps maximum. Thomas took 5+.

MORNING CHECK-IN:
  Large "Check-In" button on home screen. Tap → captures GPS silently (no map shown).
  Pre-fills: today's assigned rooms (from schichtplan), expected material deliveries,
  DWD weather at site GPS, any PM pinned instructions.
  3 taps: Tap Check-In → confirm site condition (4 icons: Normal/Problem/Safety/Weather) → done.
  POST /api/mobile/checkin → creates agentLog event → PM dashboard updates.

MORNING BRIEFING PUSH (06:30):
  Expo Push Notification from Vercel Cron (file 12).
  Notification text: "Guten Morgen Müller. Heute: Räume 9, 10. Material um 09:00. 8°C, kein Frost."
  Tap notification → opens app to Today tab with full briefing card.

EVENING CHECK-OUT:
  AI pre-fills from day's activity: rooms worked (from voice/scan submissions),
    m² completed (from aufmass entries), issues flagged, photos submitted.
  Worker confirms or adjusts. Signs off with one tap.
  Hours = checkout_time - checkin_time - logged_breaks.
  ArbZG check: if >10h → amber warning + PM alert.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Check-in GPS captures silently. Morning push delivers at 06:30. Check-out calculates hours. ArbZG alert fires.
