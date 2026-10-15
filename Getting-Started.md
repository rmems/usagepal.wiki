# Getting Started

## Install

1. Download the latest release DMG (macOS, Apple Silicon & Intel) from the upstream
   [`Halloweedev/usagepal`](https://github.com/Halloweedev/usagepal/releases/latest) releases page.
   The rmems fork publishes no releases; the app's updater endpoint in
   [tauri.conf.json](https://github.com/rmems/usagepal/blob/095e19f/src-tauri/tauri.conf.json) also points at
   `Halloweedev/usagepal/releases/latest/download/latest.json`.
2. The app auto-updates after install. For early builds (0.7.77-beta.2 is a pre-release),
   turn on **Get Beta Updates** in Settings — betas then appear in the normal in-app update button.

## First Launch

UsagePal opens a short setup window on first launch:

- A live miniature of the menu-bar app walks you through two quick gestures on a sample provider view.
- Pick which pace alerts to enable.
- Optionally start UsagePal at sign-in.

Every step can be skipped, and everything can be changed later in Settings.

## Sign In Your Providers

Sign in to your tools in their own apps or CLIs — each provider plugin declares `detect` rules
(files or env vars) and reads local credentials or data. See [Providers and Plugins](Providers-and-Plugins)
for the bundled roster, with per-provider detail in [`docs/providers/`](https://github.com/rmems/usagepal/blob/095e19f/docs/providers).

To add or remove providers later: **Settings → Plugins**. Drag providers to reorder the sidebar
and menu-bar tray order.

## Everyday Use

- Hover usage labels, warnings, and reset info for extra detail.
- Click reset times to switch between countdown and exact time.
- **Budgets** (gauge icon in the side nav, above Share) — set daily percent budgets per provider;
  see [Budgets and Pace Alerts](Budgets-and-Pace-Alerts).
- **Share** creates images of your usage.
- Click the footer countdown to refresh manually. Auto-refresh runs every 5, 15 (default), 30,
  or 60 minutes ([settings.ts](https://github.com/rmems/usagepal/blob/095e19f/src/lib/settings.ts)).
- Toggle the panel from anywhere with the customizable global shortcut.

## Build from Source

```bash
bun install
bun run tauri dev      # bundles plugins, then runs Vite + Tauri in development
bun run tauri build    # production build
bun run test           # vitest
```

`tauri dev`/`tauri build` run `bun run bundle:plugins` first
([copy-bundled.cjs](https://github.com/rmems/usagepal/blob/095e19f/copy-bundled.cjs)), which copies every `plugins/<id>` except dev-only
`mock` into `src-tauri/resources/bundled_plugins/`. Release DMGs are packaged, signed, and
notarized with [lutin](https://github.com/Halloweedev/lutin) via
[scripts/build-release.sh](https://github.com/rmems/usagepal/blob/095e19f/scripts/build-release.sh). The README warns `main` may be
unstable; use tagged versions for stable builds.

## Deeper Docs (in the source repo)

- [docs/notifications.md](https://github.com/rmems/usagepal/blob/095e19f/docs/notifications.md) — pace alerts and usage budgets
- [docs/local-http-api.md](https://github.com/rmems/usagepal/blob/095e19f/docs/local-http-api.md) — read-only local HTTP API on `127.0.0.1:6736`
- [docs/proxy.md](https://github.com/rmems/usagepal/blob/095e19f/docs/proxy.md) — SOCKS5/HTTP proxy support
- [docs/plugins/api.md](https://github.com/rmems/usagepal/blob/095e19f/docs/plugins/api.md) and [docs/plugins/schema.md](https://github.com/rmems/usagepal/blob/095e19f/docs/plugins/schema.md) — plugin host API and manifest
- [docs/app-state-architecture.md](https://github.com/rmems/usagepal/blob/095e19f/docs/app-state-architecture.md) — frontend store layout

## Privacy

UsagePal sends an anonymous usage signal to Keylight at most once per day (random install id,
app/SDK versions, platform only — no personal data, not tied to identity). Supporter license
keys are verified offline on your device.
