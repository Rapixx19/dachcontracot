# Document Management — Document Management + RAG Search
# Phase 5 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/documents/[projectId]/page.tsx
Folder tree per project. 10 Datenraum folders + project photos + general docs.

Upload: drag-and-drop → Supabase Storage → POST /api/documents/upload.
  On upload: POST /api/rag/embed → Module 2 (RAG) indexes document.
  Update datenraumFolders completion %.

File list: name, type badge, date, size, uploader.
Version history: if same filename uploaded again → keep both, label as v1/v2.

Search: POST /api/rag/search?q=...&projectId=... → Module 2 hybrid search.
  Results: document name, excerpt with highlighted term, relevance score, source.

Claude Q&A: "Frage zu Dokumenten" input → POST /api/claude/document-qa.
  Claude reads RAG chunks + answers in German with source citation.

Access control: per document set visibility: All workers / Polier only / Management only.
  Enforced via Supabase Storage signed URLs scoped by role.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Upload stores in Supabase Storage. RAG indexes. Search returns results. Claude Q&A works.
