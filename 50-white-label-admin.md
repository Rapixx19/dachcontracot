# White Label Admin — White-Label Admin Panel
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/admin/page.tsx — protected: role=owner + reseller flag only.

Tenant list (for resellers): company name, plan, aiTier, last login, monthly Claude cost, status.
Per tenant management:
  - Branding editor: logo upload, colour picker, custom domain CNAME input
  - Feature flags: toggle each module on/off (saves to tenants.featuresJson)
  - AI tier selector (1=local, 2=hybrid, 3=cloud)
  - Monthly API usage chart from usageLog grouped by model

Usage metering: per tenant, per month — Claude cost in euros (from tokensIn/Out × model rate).
Billing data export: CSV for each tenant's monthly usage.

Plan management: which features each plan includes (Basic/Pro/Enterprise).
Basic: projects, GAEB, nachtrag. Pro: + ML, agents, fast pay. Enterprise: + white-label, custom domain.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Tenant list loads for reseller. Feature toggles save to DB. Usage chart shows per-model cost.
