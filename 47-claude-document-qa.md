# Claude Document Qa — Claude: Document Q&A
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/api/claude/document-qa/route.ts
Called from Document Management search.

Input: { question, projectId, tenantId }
Process:
1. POST /api/rag/search → Module 2 → returns [{text, source, score}] chunks
2. If no chunks: return "Keine relevanten Dokumente gefunden."
3. Claude (claude-sonnet-4-5):
   Prompt: "Basierend auf diesen Dokumenten: {chunks}. Beantworte: {question}.
   Antworte auf Deutsch. Sei präzise. Zitiere die relevante Quelle."

Return: { answer, sources: [{name, excerpt}] }
Display in Document Management with source citations highlighted.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Q&A answers questions about uploaded documents. Sources cited. Returns gracefully if no docs.
