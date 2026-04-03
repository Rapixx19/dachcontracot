# Fleet Services — Versicherungen + Telekommunikation + bAV
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/services/page.tsx
Three tabs: Versicherungen, Telekommunikation, bAV.

VERSICHERUNGEN:
List all company insurances: Betriebshaftpflicht, Bauleistungsversicherung, KFZ, Rechtsschutz.
Per policy: provider, policy number, annual premium (cents), expiry date, document upload.
30-day alert via Agent 05.

TELEKOMMUNIKATION:
SIM card inventory: employee, number, monthly cost (cents), contract expiry, device.
Monthly total cost. Contract expiry alerts.

bAV (Betriebliche Altersvorsorge):
Employee list with bAV status. Monthly contribution (cents). Provider.
SOKA-Bau bAV obligation tracker (mandatory for construction).
Annual report: total contributions per employee for steuerberater.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Insurance list with alerts. SIM inventory with monthly cost total. bAV status per employee.
