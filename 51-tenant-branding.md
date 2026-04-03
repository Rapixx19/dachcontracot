# Tenant Branding — Dynamic Tenant Branding
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Load tenant branding immediately after auth.

app/(dashboard)/layout.tsx: fetch tenants row by clerkOrgId → apply CSS variables.
CSS variable application:
  document.documentElement.style.setProperty('--brand-primary', tenant.primaryColor)
  document.documentElement.style.setProperty('--brand-primary-dark', darken(tenant.primaryColor, 10))

Logo: if tenants.logoUrl exists → show in sidebar. Else: show OpenClaw default.
Custom domain: Vercel rewrites in vercel.json route {tenant}.platform.com → app with orgId injected.
  app/api/tenant-by-domain/route.ts → lookup tenants WHERE customDomain = hostname.

All sidebar orange (#F97316) becomes var(--brand-primary) — every client sees their own colour.
Every email template uses brand primary colour.

This is why Thomas (Lovable) cannot white-label — Lovable doesn't support custom domains per tenant.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Different tenants see their logo and colour. Custom domain routes to correct tenant.
