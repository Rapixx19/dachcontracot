# Claude Supplier Email — Claude: Supplier Negotiation Email
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/api/claude/supplier-email/route.ts
Called from Preisanfragen screen.

Input: { supplierId, materialType, quantity, unit, lastPriceCents, quotedPriceCents, annualVolumeEstimateCents }
Claude (claude-sonnet-4-5):
Prompt: "Schreibe eine professionelle E-Mail an einen Lieferanten. Wir benötigen {material},
  Menge {qty} {unit}. Letzter Preis: {lastPrice}. Angebotspreise: {quotedPrice}.
  Unser Jahresvolumen bei diesem Lieferanten: {annualVolume}.
  Ton: höflich aber bestimmt. Verweise auf unsere Geschäftsbeziehung und Volumen.
  Ziel: 5-8% unter dem Angebotspreis. Keine Floskeln. Max 150 Wörter."

Pre-fill Preisanfragen email textarea with result.
PM edits then sends via SMTP.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Email generates with correct price references. Result pre-fills textarea. Sending works.
