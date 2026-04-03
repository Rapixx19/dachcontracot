# Akquise Hub — Akquise-Hub — Live Tender Database
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/akquise/page.tsx
Thomas has 298 tenders. Ours adds ML match scoring, pipeline tracking, and AI application letters.

Data source: DTVP API or ibau.de scraper → stored in acquisitionCases table.
Agent 12 (Pricing Intel) refreshes daily and scores all new tenders.

Match score (0-100) calculated by Module 5: trade match, region match, size range, win-rate history.
Score explanation tooltip: "Bodenleger ✓ Bayern ✓ €50K-500K ✓ 3 ähnliche Aufträge gewonnen"

Page layout:
- KPIs: tenders today, high matches (70+), in pipeline, win-rate YTD
- Filter pills: trade type, region, score range
- Tender table: match score circle (green/amber/grey), title, authority, deadline, value, status, action
- Pipeline tab: Interessant / In Bearbeitung / Beworben / Abgelehnt / Gewonnen

Add to pipeline → create acquisitionCases row.
Claude button: POST /api/claude/bewerbung → generates German application letter.
Win/loss result → POST /api/ep/outcome → updates Module 5 and 7 models.

Saved search: save filter combination → email alert when new matching tenders arrive (Vercel Cron daily).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Tender list loads. ML scores show. Pipeline tracking saves. Claude writes application letter.
