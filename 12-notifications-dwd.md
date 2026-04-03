# Notifications Dwd — Push Notifications + DWD Weather Integration
# Phase 2 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
lib/dwd.ts — Bright Sky API wrapper (api.brightsky.dev, free, no key needed).
getWeatherForSite(lat, lng): returns current + 48h forecast.
checkFrostRisk(lat, lng): returns true if temperature <5°C in next 12 hours.
checkRainRisk(lat, lng): returns true if precipitation >70% probability.

Used in: Bauzeitenplan (amber flags), morning briefing, Projektakte weather widget.

lib/notifications.ts — Vercel Cron + Expo Push (for mobile Phase 2).
scheduleWeatherAlert(project): runs nightly at 21:00 via Vercel Cron.
  Checks DWD for all active project sites.
  If frost/rain risk: create agentLog entry (Agent 06 weather alert) + WhatsApp to PM.

Vercel Cron jobs (app/api/cron/):
  weather-check: every night 21:00
  morning-brief: every day 06:30 (per active site timezone)
  overtime-check: every 15 minutes during business hours (ArbZG)
  agent-darwin: every Sunday 01:00 (ML retraining via Module 5)

Add to vercel.json:
{ "crons": [
  { "path": "/api/cron/weather-check", "schedule": "0 21 * * *" },
  { "path": "/api/cron/morning-brief", "schedule": "30 5 * * *" },
  { "path": "/api/cron/overtime-check", "schedule": "*/15 6-20 * * 1-5" }
]}

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
DWD returns weather for project GPS. Frost alert sends WhatsApp. Cron jobs registered.
