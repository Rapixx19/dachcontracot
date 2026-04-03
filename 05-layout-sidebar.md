# Layout Sidebar — App Layout + Icon Rail Sidebar + Status Bar
# Phase 1 · Ferdinand builds — Cursor + Claude
# See .cursorrules for complete stack context, auth pattern, naming conventions, and module integration rules.

## WHAT TO BUILD
app/(dashboard)/layout.tsx — the main authenticated shell.

SIDEBAR: 52px collapsed, 200px on hover (CSS transition width 0.2s).
Expands labels + section headers only on hover. Never needs a toggle button.
Icon rail design — icon always visible, label appears on expand.
Three section groups:
  ÜBERBLICK: Mission Control (pulsing orange dot when pending), Agents (badge), Posteingang (badge)
  PROJEKTARBEIT: Projekte, Projektakte, GAEB/Kalkulation, Nachtrag (badge), Akquise (count)
  FINANZEN & BETRIEB: Margin Tracker, Fast Pay, Controlling
  UNTERNEHMEN: Fuhrpark (badge if TÜV alert), HR/Zertifikate, Compliance, Admin (owner only)
Bottom: AI-Zentrale widget (shows last 3 agent suggestions, always visible).
Below that: user avatar + name + role + online dot.

STATUS BAR (not a topbar): 44px, dark navy (#0B1628) background.
Left: current page title (breadcrumb). 
Center: "14 Agents aktiv" chip + DWD weather chip + pending count chip.
Right: primary action button (changes per page).
This bar visually communicates the system is ALIVE — not a static white topbar.

Agent pending count: query agentLog WHERE status=pending, show in sidebar badge AND status bar.
Update via SWR with 10s revalidation.

## CURSOR PROMPT
Open this file in Cursor. Type:
"Implement the feature described above. Always reference .cursorrules for the complete stack,
auth pattern (Clerk + tenantId), Drizzle query patterns, module integration rules, 
GDPR requirements (no external fonts, httpOnly cookies), and financial precision (integer cents).
TypeScript strict mode. shadcn/ui components. Tailwind CSS only."

## DONE WHEN
Sidebar hover expands. Status bar shows live agent count. Navigation works for all roles.
