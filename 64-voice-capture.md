# Voice Capture — Voice Capture + PTT Walkie-Talkie
# Phase 9 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
VOICE NOTE:
  Large hold-to-record button. Always accessible from every screen (floating button).
  expo-av recording. Release → transcription sent to /api/rag/transcribe (Whisper via Module 2).
  Transcript shown on screen (editable). Agent 02 classifies and creates appropriate DB record.

PUSH-TO-TALK:
  Agora.io React Native SDK (agora-react-native-rtc).
  Channel per project_id (workers only hear their own site).
  PTT mode: mute all, unmute only while button held. Instant, no ring.
  Hold → speaks to entire site crew. Release → audio plays on all connected devices.
  Stored 24h for late arrivals to replay.
  Install: npm install agora-react-native-rtm

LIVE TRANSLATION:
  When worker has different languagePref than PM:
  Toggle "Übersetze" → any incoming voice auto-translated.
  Pipeline: Whisper → Claude haiku /api/claude/translate → expo-speech TTS.
  Supported: DE↔TR, DE↔RO, DE↔PL, DE↔BG.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Voice recording transcribes. PTT broadcasts to site channel. Translation plays in worker language.
