# Security Hardening — Security Hardening — Headers + Self-Hosted Fonts + CSP
# Phase 7 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
next.config.ts — security headers as HTTP headers (NOT meta tags, unlike Thomas):
  X-DNS-Prefetch-Control, Strict-Transport-Security, X-Frame-Options (SAMEORIGIN),
  X-Content-Type-Options, Referrer-Policy, Permissions-Policy.
  Content-Security-Policy: no unsafe-inline in script-src (use nonces).
  font-src: self only (NO fonts.googleapis.com or fonts.gstatic.com).
  connect-src: self + *.supabase.co + api.anthropic.com + brightsky.dev only.

app/layout.tsx — self-hosted fonts:
  import localFont from 'next/font/local'
  Download Inter from rsms.me/inter/, store in /public/fonts/.
  Zero Google network requests. GDPR LG München 2022 safe.

lib/db/schema.ts — audit all table comments:
  Add retention period comments to each table:
  // projects: retain for project duration + 10 years (VOB/B §13 Abs.4)
  // users: retain for account lifetime + 30 days
  // audit_events: retain for 12 months
  // usage_log: retain for 24 months (billing audit)

No third-party analytics. Usage tracked in our own usageLog.
Test: run https://securityheaders.com on prod → target A+ rating.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
securityheaders.com shows A+. No external font requests in network tab. No PII in localStorage.
