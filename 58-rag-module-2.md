# Rag Module 2 — Module 2 — RAG Document Pipeline (Ferdinand builds — Python)
# Phase 7 · Ferdinand builds — Python
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Ferdinand builds this Python service. It runs alongside the Next.js app.
This is NOT a freelancer module — Ferdinand owns this code.

FastAPI service on port 8010.

PARSERS (one per file type):
  PDF: PyMuPDF (fitz) — extracts text preserving layout
  DOCX: python-docx — extracts paragraphs + tables
  XLSX: openpyxl — extracts cell values per sheet
  TXT: plain read with encoding detection (chardet)
  Images: Tesseract OCR (pytesseract) for scanned documents

EMBEDDING:
  Model: BAAI/bge-m3 via sentence-transformers (multilingual, 1024 dims)
  Batch: embed 20 chunks at a time
  Store: pgvector with HNSW index (m=16, ef_construction=64)
  Chunk size: 512 tokens with 50 token overlap

HYBRID SEARCH:
  Semantic: pgvector cosine similarity (weight 0.6)
  Keyword: PostgreSQL tsvector full-text search (weight 0.4)
  Fusion: Reciprocal Rank Fusion
  Return: top 5 chunks with source, score, text excerpt

ENDPOINTS:
  POST /embed — accepts file_url, project_id, tenant_id → chunks + embeds → returns chunk count
  GET /search?q=...&project_id=...&tenant_id=... → returns [{text, source, score}]
  DELETE /document?file_url=...&tenant_id=... → removes all chunks for that document

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
POST /embed returns chunk count. GET /search returns relevant chunks. Hybrid search outperforms pure semantic.
