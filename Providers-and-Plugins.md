# Providers and Plugins

Each provider is a plugin directory under [`plugins/`](https://github.com/rmems/usagepal/blob/095e19f/plugins) with `plugin.json` (manifest),
`plugin.js` (entry exporting `probe(ctx)`), `icon.svg`, and a `plugin.test.js`. At build time
[copy-bundled.cjs](https://github.com/rmems/usagepal/blob/095e19f/copy-bundled.cjs) copies every plugin except those listed in
[src/lib/dev-only-plugins.json](https://github.com/rmems/usagepal/blob/095e19f/src/lib/dev-only-plugins.json) (currently just `mock`) into
`src-tauri/resources/bundled_plugins/`.

## Bundled providers (19 at `095e19f`)

| Plugin id | Provider | Doc |
|---|---|---|
| `amp` | Amp | [amp.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/amp.md) |
| `antigravity` | Antigravity | [antigravity.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/antigravity.md) |
| `claude` | Claude | [claude.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/claude.md) |
| `cline-pass` | ClinePass | [cline-pass.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/cline-pass.md) |
| `codex` | Codex | [codex.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/codex.md) |
| `copilot` | Copilot | [copilot.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/copilot.md) |
| `cursor` | Cursor | [cursor.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/cursor.md) |
| `devin` | Devin | [devin.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/devin.md) |
| `factory` | Factory / Droid | [factory.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/factory.md) |
| `grok` | Grok | [grok.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/grok.md) |
| `jetbrains-ai-assistant` | JetBrains AI Assistant | [jetbrains-ai-assistant.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/jetbrains-ai-assistant.md) |
| `kimi` | Kimi Code | [kimi.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/kimi.md) |
| `kiro` | Kiro | [kiro.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/kiro.md) |
| `minimax` | MiniMax | [minimax.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/minimax.md) |
| `opencode-go` | OpenCode Go | [opencode-go.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/opencode-go.md) |
| `openrouter` | OpenRouter | [openrouter.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/openrouter.md) |
| `perplexity` | Perplexity | [perplexity.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/perplexity.md) |
| `synthetic` | Synthetic | [synthetic.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/synthetic.md) |
| `zai` | Z.ai | [zai.md](https://github.com/rmems/usagepal/blob/095e19f/docs/providers/zai.md) |

The README's "Supported Providers" list names 17 of these; Perplexity and Synthetic have plugins
and provider docs but are not listed there.

## OpenCode Go (0.7.77-beta.2 fix)

Besides web quota bars, the OpenCode Go plugin reads the local OpenCode history
(`~/.local/share/opencode/opencode.db`, read-only) for Today / Yesterday / Last 30 Days / Usage Trend /
per-model lines. Since `5dbcdf2` it reads OpenCode V2 `session_message` rows (role in the `type`
column, provider/model under `$.model`, cache tokens under `$.tokens.cache.*`) as well as the older
`message` table, filters the window on the indexed `time_created` column to stay within the host's
15 s SQLite deadline, and renders "$0.00" for days with no spend.

## Writing a plugin

- Manifest, output schema, and lifecycle: [docs/plugins/schema.md](https://github.com/rmems/usagepal/blob/095e19f/docs/plugins/schema.md)
- Host API (`ctx.host.log`, `fs`, HTTP, env, etc.): [docs/plugins/api.md](https://github.com/rmems/usagepal/blob/095e19f/docs/plugins/api.md)
- Manifests declare `detect` rules (e.g. files or env vars), `links`, `brandColor`, and the `lines`
  the plugin can emit (see [plugins/opencode-go/plugin.json](https://github.com/rmems/usagepal/blob/095e19f/plugins/opencode-go/plugin.json)).

Note: docs/plugins/schema.md's overview names a Tauri command `run_plugin_probes(pluginIds?)`; at
`095e19f` the command is `start_probe_batch`, with results streamed as `probe:result` events
(see [Architecture](Architecture)).
