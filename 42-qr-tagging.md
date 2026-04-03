# Qr Tagging — QR Code Room + Material Tagging
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/qr/page.tsx + Expo scanner in Phase 2.

Web: generate QR codes per room and per project. Print A5 sheets.
QR code URL: /scan?type=room&projectId=X&roomId=Y (or /scan?type=material&materialId=Z).
When scanned (field app Phase 2): deep-links to correct room in field app.
When scanned (web): opens Projektakte → correct gate panel.

Generate QR codes button in Projektakte → Downloads ZIP of all room QR codes as A5 PDFs.
Material QR: PM generates for warehouse items → worker scans when taking to site → inventory movement.

Supabase Storage for QR code images. react-qr-code library for generation.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
QR codes generate as A5 PDFs. ZIP download works. Material QR links to inventory record.
