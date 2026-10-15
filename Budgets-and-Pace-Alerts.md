# Budgets and Pace Alerts

UsagePal can send OS notifications when a usage meter is on pace to run out, and — since
0.7.77-beta.1/beta.2 — when you exceed a personal daily budget. User-facing reference:
[docs/notifications.md](https://github.com/rmems/usagepal/blob/095e19f/docs/notifications.md).

## Budgets tab (0.7.77-beta.2)

Added in `f7aca29` ("dedicated Budgets tab with daily and per-day plan budgets"). The tab is the
**gauge** icon in the side nav, directly above Share ([side-nav.tsx](https://github.com/rmems/usagepal/blob/095e19f/src/components/side-nav.tsx));
it replaced the earlier flat budget list inside notification settings.

Page: [src/pages/budgets.tsx](https://github.com/rmems/usagepal/blob/095e19f/src/pages/budgets.tsx)

- **Day strip** — today plus the next six days (`PLANNABLE_DAYS = 7`). Pick a day, then set a
  percent per enabled provider. If the tab stays open across midnight the view moves forward to the
  new today rather than staying on yesterday.
- **Percent input** — 1–100, with quick presets **10 / 20 / 50**, a custom −/+ stepper in 5-point
  steps (stepping up from empty starts at 5%), and a typed field that reverts invalid input. Clearing
  the field removes that day's budget.
- **Today vs. planned days** — a budget set for today snapshots every meter's current used fraction
  and measures usage *from that moment*; the row shows "Set today at …". Budgets for future days are
  stored without a snapshot ("Planned for …") and start tracking at midnight.
- **Live meters** — each provider's progress meters show "N% of B% today", turning into
  "Over budget — N% of B% today" once crossed. Without a live budget the bar shows window usage for context.
- **Master switch** — the **Over Budget alerts** checkbox at the top toggles the `budgetExceeded`
  notification setting without deleting any budgets.

## Budget data model

Store: [src/stores/app-budgets-store.ts](https://github.com/rmems/usagepal/blob/095e19f/src/stores/app-budgets-store.ts) (zustand); types and
helpers in [src/lib/pace-notifications.ts](https://github.com/rmems/usagepal/blob/095e19f/src/lib/pace-notifications.ts); persistence in
[src/lib/settings.ts](https://github.com/rmems/usagepal/blob/095e19f/src/lib/settings.ts) under the store key `budgets`.

```ts
type ProviderBudget = {
  percent: number                    // 1–100
  day: string                        // local day key YYYY-MM-DD
  baselines: Record<string, number>  // metricKey -> used fraction at set time
  setAt: number                      // unix ms, for "Set today at …"
}
type DailyBudgetMap = Record<providerId, Record<day, ProviderBudget>>
```

- `setBudget(providerId, percent | null, snapshot?, day = today)` sanitizes the percent and
  snapshot, writes or deletes the day entry, and persists.
- On load, `sanitizeDailyBudgetMap` drops malformed entries and `prunePastBudgets` removes days
  before today. Only the entry for today (`isBudgetCurrent`) can fire.
- A meter is over budget when `usedFraction − baseline ≥ percent / 100`; a meter with no
  snapshot captures its first reading as the baseline without firing.

## Notification triggers

| Trigger | Fires when |
|---|---|
| **Almost Out** | A limit drops below 10% remaining for the current window. |
| **Cutting It Close** | Projected end-of-period usage moves into "close to the limit". |
| **Will Run Out** | A limit is projected to finish before the window resets. |
| **Session Reset** | A session meter returns to 0% used after previous usage. |
| **Over Budget** | Usage since the budget was set crosses today's budget percent for that provider. |

Behaviour (from `evaluate`/`transitions` in pace-notifications.ts and docs/notifications.md):
once per metric per reset window; the first reading after launch is only a baseline; "Cutting It Close"
and "Will Run Out" fire on worsening edges only; pace alerts go quiet at 99–100% used, but crossing
straight past a budget to exhaustion still sends Over Budget; no budget means no Over Budget alert.

## Flow

```mermaid
flowchart LR
  BT["Budgets tab<br/>src/pages/budgets.tsx"] -->|"setBudget(provider, %, snapshot, day)"| BS["app-budgets-store"]
  BS -->|"saveBudgetMap"| ST[("Tauri store key: budgets")]
  ST -->|"loadBudgetMap + prune past days"| BS
  PR["probe:result events<br/>(each refresh)"] --> PS["plugin state / meters"]
  PS --> UPN["use-pace-notifications"]
  BS --> UPN
  NS["app-notifications-store<br/>(trigger toggles)"] --> UPN
  UPN -->|"evaluate() milestones"| INV["invoke send_pace_notification"]
  INV --> RS["Rust notifications.rs<br/>OS notification"]
```

Evaluation runs on every scheduled refresh, so alerts fire while the panel is closed. Notification
delivery is best-effort and depends on OS permission.
