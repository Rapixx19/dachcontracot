# Beschaffung — Beschaffungsmanagement — Procurement
# Phase 4 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/beschaffung/page.tsx
Full procurement workflow: Bedarf → Freigabe → Bestellung → Wareneingang.

Bedarfsanforderung form: material, quantity (auto-suggested from Module 6 aufmass),
  project, gate, requested by, urgency.

Freigabematrix (configurable in Platform Settings file 53):
  <€500: auto-approve
  €500-5000: PM approval (WhatsApp button)
  >€5000: owner approval (WhatsApp button)

When approved → draft Bestellung → check Preisbibliothek for best supplier + price.
Module 10 optimisation suggestion (for roll materials): show optimal quantity.
Send Bestellung via email (POST /api/email/send with supplier template).

Wareneingang: worker confirms delivery via field app (Phase 2) or PM taps "Received".
  On receipt → create costEntries row (amountCents from invoice) → triggers Module 9 update.

Analytics tab: procurement spend by category, by supplier, by project. Monthly trend.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Requisition workflow complete. Freigabematrix applies. Delivery confirmation creates cost entry.
