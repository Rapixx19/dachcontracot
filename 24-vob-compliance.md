# Vob Compliance — VOB/B Compliance Desk
# Phase 4 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/compliance-desk/page.tsx
All open VOB/B deadlines across all projects. Colour-coded by urgency.

Deadline types auto-detected by Agent 05:
- §13 VOB/B Mängelbeseitigung: 12 days from Abnahme to fix defects
- §16 VOB/B Zahlungsfrist: 18 days from invoice to payment (escalate if overdue)
- §6 VOB/B Behinderung: must notify within 3 days of obstruction start
- §2 Abs.3 VOB/B Mengenabweichung: claim within project duration

Table columns: Deadline type, Project, Event date, Deadline date, Days remaining
  (green >7, amber 3-7, red <3), Draft letter status, Action.

Letter status: AI-drafted (purple), Approved (green), Sent (blue).
Action button: "Brief prüfen" → opens letter in modal → "Senden" button.
Sending: POST /api/vob/send → email via SMTP + WhatsApp to client + audit event.

Filter: by project, by urgency, by type.
Agent 05 creates agentLog entries when new deadlines are detected.
This screen is the display layer for those log entries.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Deadline table renders. Colour coding works. Letter modal opens. Sending updates status.
