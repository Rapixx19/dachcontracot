# Subcontractor Nu — Subunternehmer (NU) Management + Rating
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/nu/page.tsx
NU company registry with anonymous rating network (our competitive moat over time).

NU list: company name, trade, region, rating score (average of all ratings from our tenants — anonymised),
  last project together, active contracts.

Rating system (when project closes with NU):
  Rate on 5 dimensions: Pünktlichkeit, Qualität, Kommunikation, Dokumentation, Nachtragsverhalten.
  Ratings stored anonymised — no company sees who rated whom.
  NU sees only aggregate score. PM sees aggregate + "7 Unternehmen haben bewertet."

NU contract management: active NU contracts per project with value, scope, deadline.
  §631 BGB reminder for NU acceptance before payment.

Blacklist flag: PM can flag NU with reason. Only visible within own tenant.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
NU list loads with ratings. Rating form saves anonymously. Contract list correct. Flag works.
