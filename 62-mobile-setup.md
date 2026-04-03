# Mobile Setup — Mobile Field App — React Native + Expo Setup (Phase 2)
# Phase 9 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
apps/mobile in Turborepo monorepo.
npx create-expo-app@latest apps/mobile --template blank-typescript

Dependencies:
expo-camera, expo-av, expo-location, expo-barcode-scanner,
expo-sqlite, expo-notifications, expo-file-system, expo-media-library,
expo-task-manager, @react-native-ml-kit/text-recognition

Shared code from packages/db — use Drizzle with expo-sqlite adapter.
Auth: Clerk Expo SDK → same JWT, different storage (expo-secure-store not localStorage).

Navigation: Expo Router (file-based, same mental model as Next.js App Router).
Two navigation trees based on Clerk role:
  worker: tabs (Today, Scan, Voice, Team, Me)
  management: tabs (Sites, Projects, Team, Messages, Reports)

Theme: same CSS variables mapped to React Native StyleSheet.
Primary orange = #F97316. Dark sidebar = #0B1628.

Offline first: expo-sqlite stores project + aufmass data locally.
Sync on reconnect: POST /api/mobile/sync with delta since last sync.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Expo app runs on device. Auth works. Navigation renders correct tabs per role. Offline data persists.
