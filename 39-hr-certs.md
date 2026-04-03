# Hr Certs — HR — Qualifications + Certificates
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/hr/page.tsx
Worker qualification tracking. All trade certificates, licences, safety training.

KPIs: total workers, expiring certs (<60 days), SOKA-Bau compliant count, bAV enrolled count.
Worker table: name, role, trade cert (with expiry), Führerschein, Absturzsicherung,
  First Aid, SOKA-Bau category, bAV status.

Expiry alerts: 60-day warning (amber), 30-day (red). Agent 05 sends WhatsApp at 60 days.
Certificate upload: scan → Supabase Storage → linked to worker profile.

SOKA-Bau category auto-detect: based on trade cert type (Facharbeiter=FG4, Hilfsarbeiter=FG2 etc).
Regielohn rate per worker: stored as regielohnRateCents in workers table.
  Used by Module 11 for Regie invoice calculation.

Export: worker certificate summary for site access documentation (PDF).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Worker list loads. Expiry badges appear. Certificate uploads link to profile. Export generates PDF.
