# Clerk Auth Roles — Clerk Auth + 6 Roles + Middleware + Webhooks
# Phase 1 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Create middleware.ts protecting all dashboard routes (see .cursorrules → AUTH PATTERN).
Create app/(auth)/sign-in and sign-up pages with Clerk components.
Create lib/auth.ts: getTenantId(), getUserRole(), requireRole() helpers.

Create app/api/webhooks/clerk/route.ts:
- user.created → insert into users table with role=owner, tenantId=userId
- organization.created → insert into tenants table with clerkOrgId, companyName
- organization_membership.created → insert/update users with correct tenantId

Roles and access:
owner: all screens + billing + admin
director: all screens except billing
pm: projects + nachtrag + aufmass + documents + team
bauleiter: assigned projects + aufmass + gates
vorarbeiter: same as bauleiter
worker: field app only (Phase 2)
viewer: read-only

Create useFeatureFlag(flag) hook reading from tenants.featuresJson:
const features = { gaeb: true, ml: true, nachtrag: true, mobile: false, fastpay: true }

Create <FeatureGate flag="nachtrag"> wrapper component.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Login creates user + tenant rows. Middleware blocks unauthenticated routes. Roles redirect correctly.
