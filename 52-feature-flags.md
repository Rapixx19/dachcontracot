# Feature Flags — Per-Tenant Feature Flags + useFeatureFlag
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Components never directly check DB for feature flags — use the hook.

lib/hooks/useFeatureFlag.ts:
  Reads from Clerk org metadata (synced from tenants.featuresJson via webhook).
  Returns boolean. Triggers Suspense if loading.

components/shared/FeatureGate.tsx:
  <FeatureGate flag="ml" fallback={<UpgradeBanner/>}>
    {children}
  </FeatureGate>

Wrap every premium feature. Flags:
  gaeb: GAEB upload (Basic+)
  ml: ML predictions (Pro+)
  nachtrag: Nachtrag detection (Basic+)
  fastpay: Fast Pay (Pro+)
  agents: Agent monitoring (Pro+)
  mobile: Field app (Pro+)
  whitelabel: Admin panel (Enterprise)
  bautagebuch: Auto-generated diary (Pro+)

Toggle in admin panel → update tenants.featuresJson → sync to Clerk org metadata via API.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Feature gates work. Premium screens show upgrade banner when flag off. Toggle in admin updates instantly.
