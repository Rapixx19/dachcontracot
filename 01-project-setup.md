# Project Setup — Project Setup + Monorepo
# Phase 1 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
npm create turbo@latest openclaw-os
Choose: npm workspaces.
Structure: apps/web (Next.js 15), packages/db (Drizzle schema), packages/ui (shadcn).

Install in apps/web:
npm install @clerk/nextjs @anthropic-ai/sdk drizzle-orm postgres react-konva konva lucide-react recharts
npm install -D drizzle-kit @types/node

Create .env.local with ALL vars:
DATABASE_URL=postgresql://...supabase.co:5432/postgres
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_...
CLERK_SECRET_KEY=sk_...
CLERK_WEBHOOK_SECRET=whsec_...
ANTHROPIC_API_KEY=sk-ant-...
MODULE_GAEB_URL=http://localhost:8001
MODULE_ML_URL=http://localhost:8002
MODULE_CALC_URL=http://localhost:8003
MODULE_EP_URL=http://localhost:8004
MODULE_NACHTRAG_URL=http://localhost:8005
MODULE_MARGIN_URL=http://localhost:8006
MODULE_WASTE_URL=http://localhost:8007
MODULE_REGIE_URL=http://localhost:8008
MODULE_COMPARE_URL=http://localhost:8009
MODULE_RAG_URL=http://localhost:8010
META_WHATSAPP_TOKEN=
META_PHONE_NUMBER_ID=
SMTP_HOST=
SMTP_USER=
SMTP_PASS=

Create lib/db/index.ts (see .cursorrules → DRIZZLE ORM RULES).
Create drizzle.config.ts (see .cursorrules).
Create lib/modules/config.ts (see .cursorrules → MODULE INTEGRATION).
Create lib/money.ts (see .cursorrules → FINANCIAL PRECISION).
Create lib/claude/client.ts (see .cursorrules → CLAUDE API PATTERN).
Create docker-compose.yml with Redis service.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
`npm run dev` starts without errors. Supabase connects. Clerk dashboard shows app.
