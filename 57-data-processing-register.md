# Data Processing Register — Verfahrensverzeichnis + Employee Disclosure
# Phase 7 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/admin/datenschutz/page.tsx — Art. 30 GDPR register.
Only visible to owner role.

Table of processing activities (5 rows):
  1. Projektverwaltung: basis=Art.6(1)(b), subjects=Mitarbeiter+Auftraggeber, processors=Supabase+Vercel, retention=Projektdauer+10J
  2. Authentifizierung: basis=Art.6(1)(b), subjects=Nutzer, processors=Clerk, retention=Account+30Tage
  3. KI-Verarbeitung: basis=Art.6(1)(f), subjects=indirekt, processors=Anthropic (EU addendum), retention=nicht gespeichert
  4. Zeiterfassung: basis=Art.6(1)(c) ArbZG, subjects=Mitarbeiter, processors=Supabase, retention=2 Jahre
  5. Audit-Protokollierung: basis=Art.6(1)(f), subjects=Nutzer, processors=Supabase, retention=12 Monate

Employee monitoring disclosure (Art. 13 + §26 BDSG):
  In onboarding wizard Step 2 (file 04): mandatory acknowledgement of monitoring.
  Text: "Diese Plattform protokolliert Nutzeraktionen (Anmeldung, Dateiuploads, Genehmigungen)
  aus Sicherheitsgründen für 12 Monate. Rechtsgrundlage: Art. 6 Abs. 1 lit. f DSGVO.
  Ihr Datenschutzbeauftragter: [email]. Auskunftsrecht: [link/datenschutz]."

Data deletion request: button in Settings → creates ticket in admin → owner manually exports + deletes.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Register table renders. Employee disclosure shown in onboarding. Deletion request creates ticket.
