# Ml Badges — ML Prediction Badges on Existing Screens
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Add ML prediction badges to existing screens. Module 5 must be running.
These are non-blocking additions — screens work fine without them (graceful degradation).

Badges to add:
1. GAEB Kalkulation header: Win-Rate % (Model 5) + Bid Margin % (Model 1) — already in file 21.
2. Project list: Delay Risk % per project row (Model 2). Colour: green<20%, amber 20-50%, red>50%.
3. Bauzeitenplan: delay risk badge per gate (Model 2).
4. Schichtplan: worker quality score sparkline per row (Model 4).
5. Preisbibliothek: Prophet price forecast line on price history chart (Model 6).
6. Margin Tracker: Bayesian posterior with confidence band (Model 9).

Component: components/shared/MLBadge.tsx
Props: model, value, confidence, unit
Shows: value + confidence level ('KI-Benchmark' | 'Frühe Daten' | 'Datenbasiert')
Grey skeleton if Module 5 unavailable.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Badges appear on correct screens. Skeleton shows when module unavailable. Confidence levels display.
