# Tenant Onboarding — Tenant Onboarding Wizard — 5 Steps
# Phase 1 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
When new user has no tenant config: redirect to /onboarding.
5-step wizard with progress bar. Saves incrementally so no data lost on refresh.
After step 5: redirect to /dashboard.

Step 1 — Unternehmensdaten: company name, address, Steuernummer, USt-IdNr
Step 2 — Hauptgewerk: dropdown (Bodenleger/Estrich/Maurer/Beton/Dachdecker/Putzer/
  Fliesen/Maler/Trockenbau/Zimmermann/Tiefbau/Fassade/Gemischt).
  Also: Employee monitoring disclosure (Art. 13 GDPR + §26 BDSG):
  "Diese Plattform protokolliert Nutzeraktionen aus Sicherheitsgründen (12 Monate).
   Datenschutz: [link]. Datenschutzbeauftragter: [email]."
  User must check acceptance before proceeding.
Step 3 — Team einladen: email inputs + role selector. Send Clerk invites. Skip button.
Step 4 — Branding: logo upload → Supabase Storage → tenants.logoUrl.
  Colour picker → tenants.primaryColor. Live preview. Skip button.
Step 5 — Fertig: summary + "Erstes Projekt anlegen" CTA.

API: PATCH /api/onboarding — update tenant fields step by step.
Guard: if tenant.companyName exists → skip to dashboard.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
New signup completes wizard. Data in tenants table. Branding persists on next login.
