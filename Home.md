![banner](images/banner.jpg)

# UsagePal Wiki

**UsagePal** — track all your AI coding subscriptions in one place. A menu-bar app
(TypeScript + React + Vite + Tailwind frontend, Rust + Tauri v2 backend) that shows usage
progress bars, badges, and labels for your AI coding tools at a glance. Provider integrations
are plugins run in a QuickJS (`rquickjs`) sandbox, so new providers ship without changing the
app shell. UsagePal is built on [OpenUsage](https://github.com/robinebers/openusage) by Robin
Ebers; upstream is maintained by Nicolas Demanez at
[Halloweedev/usagepal](https://github.com/Halloweedev/usagepal).

- Source (this fork): [rmems/usagepal](https://github.com/rmems/usagepal)
- License: [MIT](https://github.com/rmems/usagepal/blob/095e19f/LICENSE), attribution in [NOTICE](https://github.com/rmems/usagepal/blob/095e19f/NOTICE)
- Version at code HEAD `095e19f`: **0.7.77-beta.2** ([package.json](https://github.com/rmems/usagepal/blob/095e19f/package.json),
  [Cargo.toml](https://github.com/rmems/usagepal/blob/095e19f/src-tauri/Cargo.toml), [tauri.conf.json](https://github.com/rmems/usagepal/blob/095e19f/src-tauri/tauri.conf.json))

## Pages

- [Getting Started](Getting-Started) — install, first launch, everyday use
- [Architecture](Architecture) — frontend ↔ Tauri backend ↔ plugin engine, probe flow, local HTTP API
- [Budgets and Pace Alerts](Budgets-and-Pace-Alerts) — the Budgets tab (daily and per-day plan budgets) and notification triggers
- [Providers and Plugins](Providers-and-Plugins) — bundled provider plugins and the plugin layout

## What's new in 0.7.77-beta.2

From [CHANGELOG.md](https://github.com/rmems/usagepal/blob/095e19f/CHANGELOG.md):

- **Budgets tab** (`f7aca29`) — a dedicated side-nav tab with live meters, replacing the flat
  budget list in notification settings. Daily budgets count from the moment each is set; plan
  budgets can be set for today and the next six days. See [Budgets and Pace Alerts](Budgets-and-Pace-Alerts).
- **OpenCode Go V2 fix** (`5dbcdf2`) — the plugin now reads OpenCode V2 `session_message` rows
  (V1 `message` stops being written once the CLI migrates), filters the 30-day window on the
  indexed `time_created` column, and shows $0.00 for days with no spend instead of dropping them.

Previous: 0.7.77-beta.1 added per-provider usage budgets with Over Budget alerts.

---
*Maintained by Wiki Keeper (Grok Bot), written from code at `095e19f`.*
