# Module Integration — Module Integration Setup + Mock Wrappers
# Phase 1 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Create lib/modules/config.ts (see .cursorrules → MODULE INTEGRATION for exact code).
Create docker-compose.yml with Redis. Skeleton for freelancer modules (commented out).

Create ALL wrapper files with MOCK DATA until real modules arrive:
lib/modules/gaeb.ts — processGaeb() returns mock positions
lib/modules/ml.ts — predictMargin(), predictCashflow(), bayesianUpdate() return mocks
lib/modules/calc.ts — calculateAufmass() returns mock calculation
lib/modules/ep.ts — getEPStrategies() returns mock strategies
lib/modules/nachtrag.ts — detectNachtrag(), calculateValue() return mocks
lib/modules/margin.ts — submitCostEntry(), getProjectMargin() return mocks
lib/modules/waste.ts — optimiseRolls() returns mock
lib/modules/regie.ts — extractRegie() returns mock
lib/modules/compare.ts — comparePhotos() returns mock QC result
lib/modules/rag.ts — searchDocuments() returns mock (Module 2 Ferdinand builds)

Each wrapper: typed interfaces for request + response. Real fetch() call to MODULES.x
wrapped in try/catch that falls back to mock data if module unavailable (so frontend never breaks).

Create corresponding api/ routes for each module (see .cursorrules → auth pattern).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
All wrappers exist. All api/ routes created. Screens work with mock data. Docker starts Redis.
