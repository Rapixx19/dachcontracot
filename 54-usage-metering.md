# Usage Metering — Claude API Usage Metering + Billing Data
# Phase 6 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Middleware wrapper that logs every Claude API call to usageLog.

lib/claude/client.ts — wrap every messages.create():
  const response = await claude.messages.create(params)
  await db.insert(usageLog).values({
    tenantId,
    model: params.model,
    tokensIn: response.usage.input_tokens,
    tokensOut: response.usage.output_tokens,
    costUsd: calculateCost(params.model, response.usage),
    endpoint: callerEndpoint,
  })
  return response

Cost rates (approximate):
  claude-haiku-4-5: $0.0008/1K in + $0.004/1K out
  claude-sonnet-4-5: $0.003/1K in + $0.015/1K out
  claude-opus-4-5: $0.015/1K in + $0.075/1K out

Admin panel shows: monthly cost per tenant, per model breakdown, per endpoint breakdown.
Tenant settings shows: this month cost + included in plan.
Alert when tenant approaches plan limit (email to owner).

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Every Claude call logged. Admin panel shows per-tenant cost. Monthly totals accurate.
