# Fast Pay — Fast Pay — Subcontractor Early Payment
# Phase 4 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/fastpay/page.tsx
Thomas has this and it is genuinely innovative. NU pays invoice early (5 days) in exchange for Skonto.

NU invoice list from costEntries WHERE category=nu AND status!=paid.
Per invoice: NU company, invoice amount (from cents), standard due date, early payment offer,
  Skonto rate (configurable, default 2.5%), savings amount, acceptance status.

Send offer button → POST /api/fastpay/offer:
  - Creates offer record in DB
  - Sends WhatsApp to NU with amount and early payment deadline
  - NU replies (or declines) via WhatsApp webhook

Acceptance: if NU accepts → mark invoice as fast-pay-accepted → PM notified to pay early.
Savings dashboard: total saved via Skonto this year, acceptance rate per NU, volume processed.

NU preference learning: if NU has accepted 3+ times → show "KI: Wahrscheinlich akzeptiert" badge.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Offer sends via WhatsApp. WhatsApp reply updates status. Savings total calculates correctly.
