# Agent Runtime Setup — Module 3 — Celery + Redis + Kafka Setup (Ferdinand builds)
# Phase 8 · Ferdinand builds — Python
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
Ferdinand builds the agent runtime. This is the heart of the proactive system.

STACK:
  Celery 5+ as task queue (workers consume tasks)
  Redis on port 6379: broker (DB=0) + result backend (DB=1)
  Kafka KRaft (no ZooKeeper) as event bus
  SSE from Next.js /api/agents/feed for frontend

KAFKA TOPICS (one per agent trigger event):
  gaeb.file.detected, site.photo.submitted, site.voice.submitted,
  gate.completed, vob.deadline.approaching, material.needed,
  project.staffed, document.approved, owner.briefing.scheduled,
  gate.photo.qc.submitted, cost.entry.submitted, gaeb.priced,
  project.completed, weekly.retrain.due

CELERY CONFIG:
  task_acks_late = True (no data loss if worker crashes)
  task_reject_on_worker_lost = True
  task_serializer = 'json'
  broker_url = REDIS_URL + '/0'
  result_backend = REDIS_URL + '/1'

AGENT 00 — ORCHESTRATOR:
  Consumes ALL Kafka topics.
  Routes events to correct agent workers.
  Logs every routing decision to agentLog via Supabase client.

Directory structure:
  agents/
    __init__.py
    config.py        (Celery app, Kafka consumer config)
    base.py          (BaseAgent class: log_action, get_tenant_config, send_whatsapp)
    orchestrator.py  (Agent 00)
    gaeb_intake.py   (Agent 01)
    site_intel.py    (Agent 02)
    ... etc

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Celery workers start. Redis connects. Kafka topics created. Agent 00 routes events to correct workers.
