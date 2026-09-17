# Getting Started

## Install

1. Grab the latest release DMG (macOS, Apple Silicon & Intel).
   - The README's download link points at the upstream
     [`Halloweedev/usagepal`](https://github.com/Halloweedev/usagepal/releases/latest)
     releases page — check the rmems fork's own releases for fork builds.
2. The app auto-updates after install. For early builds, turn on **Get Beta Updates**
   in Settings — betas then appear in the normal in-app update button.

## First Launch

UsagePal opens a short setup window on first launch:

- A live miniature of the menu-bar app walks you through two quick gestures on a
  sample provider view.
- Pick which pace alerts to enable.
- Optionally start UsagePal at sign-in.

Every step can be skipped, and everything can be changed later in Settings.

## Sign In Your Providers

Sign in to your tools (Claude, Cursor, Codex, and others) in their own apps —
UsagePal detects local provider data and shows the providers it can read.
See the README's **Supported Providers** list for the full roster
(Amp, Antigravity, Claude, ClinePass, Codex, Copilot, Cursor, Factory/Droid, Grok,
JetBrains AI Assistant, Kiro, Kimi Code, MiniMax, OpenCode Go, OpenRouter, Devin, Z.ai),
with per-provider detail in `docs/providers/` in the source repo.

To add or remove providers later: **Settings → Plugins**. Drag providers to reorder
the sidebar and menu-bar tray order.

## Everyday Use

- Hover usage labels, warnings, and reset info for extra detail.
- Click reset times to switch between countdown and exact time.
- **Share** creates polished images of your usage.
- Click the footer countdown to refresh manually.
- Toggle the panel from anywhere with the customizable global shortcut.

## Deeper Docs (in the source repo)

- `docs/notifications.md` — pace alerts
- `docs/local-http-api.md` — local HTTP API on `127.0.0.1:6736`
- `docs/proxy.md` — SOCKS5/HTTP proxy support
- `docs/plugins/api.md` — plugin API for adding providers
- README "Build from source" — `bun install`, then `bun run tauri dev` / `bun run tauri build`

## Privacy

UsagePal sends an anonymous usage signal to Keylight at most once per day (random
install id, app/SDK versions, platform only — no personal data, not tied to identity).
License keys, if any, are verified offline on your device.
