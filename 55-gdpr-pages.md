# Gdpr Pages — GDPR — Datenschutz + Impressum + Cookie Notice
# Phase 7 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Thomas has broken links (redirect to homepage). We have real legal pages.

app/(legal)/datenschutz/page.tsx — Privacy Policy (German):
  Sections: Verantwortlicher, Datenerhebung, Rechtsgrundlagen, Auftragsverarbeiter (list all),
  Beschäftigtendaten (§26 BDSG), KI-Verarbeitung (Claude API EU addendum),
  Aufbewahrungsfristen, Rechte der Betroffenen, Kontakt.
  Auftragsverarbeiter table: Supabase (DB, Frankfurt), Vercel (Hosting, Frankfurt),
    Clerk (Auth, EU DPA), Anthropic (KI, EU Addendum), Meta Cloud API (WhatsApp, EU DPA).

app/(legal)/impressum/page.tsx — Legal Notice (German DDG §5):
  Name, Anschrift, Telefon, E-Mail, Handelsregister, USt-IdNr, Verantwortlicher.
  Auto-populated from tenants table (companyName, address, steuernummer, ustIdNr).
  Each tenant gets their own Impressum.

components/shared/CookieBanner.tsx:
  Shows on first authenticated session. Simple: "Wir verwenden nur technisch notwendige Cookies
  (Anmeldesitzung über Clerk). Keine Tracking-Cookies. Datenschutz: [link]."
  One "Verstanden" button. Stores acceptance in localStorage (no cookie needed for banner itself).
  We use Clerk httpOnly cookies (strictly necessary, no consent needed).

Both pages linked from sidebar footer and email footers.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Both pages render real content. Cookie banner shows first session then disappears. Links work.
