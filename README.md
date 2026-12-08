# herdr-agent-usage

A [Herdr](https://herdr.dev) plugin that puts each agent's model, context, and
subscription quota in the Agent sidebar, grouped by Space.

[![CI](https://github.com/odiumuniverse/herdr-agent-usage/actions/workflows/ci.yml/badge.svg)](https://github.com/odiumuniverse/herdr-agent-usage/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

<img src="docs/screenshots/sidebar-gauges.png" alt="Space-grouped gauges sidebar" width="320">

Supports Claude Code, Codex, Grok, Agy (Antigravity), OpenCode, Pi, omp, Devin,
Muse Code, Cursor, and Kilo Code.

## What you get

- **A brand icon per agent** in place of Herdr's status ring. It turns yellow
  while the agent works, teal when it finishes, and white once you focus the
  pane or move focus away from it.
- **Quota meters.** The default `gauges` layout draws a bar beside each number:
  context (`cx`) and the provider's `5h`, `7d`, and `30d` windows. Numbers show
  remaining or used quota; colours always show what is left.
- **One quota row per payer.** Tabs in one Space that draw on the same quota
  share a single row and keep their own model, topic, and context. Codex, Grok,
  Devin, Cursor, and Muse share by login; Claude by the account of the
  session's `CLAUDE_CONFIG_DIR`; omp, Pi, Kilo, and OpenCode by the account the
  session bills. A tab whose payer cannot be proven keeps its own row, and so
  does every Agy tab.
- **Agent order.** By default each Space lists the pane with the least quota
  left first. `tabs` keeps tab order instead; `prefix+shift+o` switches between
  them. Both draw an account's tabs together. Herdr's own order shares a row
  only between adjacent tabs.
- **Low-quota alerts**, off until you set a threshold.

Empty fields collapse. Cache and TTL fields are off by default.

## Install

You need Herdr 0.9.0+, macOS or Linux, rustup (it fetches the toolchain pinned
in `rust-toolchain.toml`), and at least one supported agent CLI.

```sh
git clone https://github.com/odiumuniverse/herdr-agent-usage.git
cd herdr-agent-usage
./install.sh
```

The script builds the plugin, links it into Herdr, and runs `configure`. By
default it sets up every supported agent; `./install.sh --agent
claude,codex,omp` sets up only those. It also takes over an old `herdr-agent-quota` install. `./install.sh --help` lists
every option. Restart a running agent only when it has to load a new hook or
Herdr integration.

### Let a coding agent finish

The script does not map the icon font in your terminal, install Herdr
integrations, or ask for the one-time macOS Keychain approval that Cursor and
Muse need. Paste this into Claude, Codex, Cursor, or any coding agent on the
machine that runs Herdr:

```
Set up herdr-agent-usage on this computer. Clone
https://github.com/odiumuniverse/herdr-agent-usage, or use this working tree if
it is that repo, and follow docs/agent-setup.md from the top. Do not stop after
./install.sh: the job is done when Herdr's Agent sidebar shows brand icons and
quota for the agent CLIs I actually have.
```

Every step and command is in [docs/agent-setup.md](docs/agent-setup.md).

### Upgrade

```sh
git pull --ff-only
./install.sh
```

The upgrade keeps your preferences, repairs the configuration it manages,
refreshes quota, and resumes background updates. You do not need to clear
caches or stop the watcher.

## Settings

Press `prefix+shift+q`. If that key is taken, run:

```sh
herdr plugin pane open --plugin herdr-agent-usage --entrypoint settings --focus
```

<img src="docs/screenshots/settings.png" alt="Agent quota settings" width="760">

| Setting | Options |
| --- | --- |
| Percentages | Remaining or used. Colours always show what is left. |
| Layout | `gauges` (default) adds a bar beside each number; `packed` groups related fields; `stacked` puts each field on its own row. |
| Fields | Provider, topic, model, context, and short/long/monthly quota are on; cache and TTL are optional. |
| Row gap | Zero or one blank line between agents. |
| Agent order | By Space, least quota first (default); by Space in tab order; or Herdr's own order. |
| Sidebar pacing | Off by default. On shows signed pace on `5h`/`7d` rows. |
| StatusLine pace | On by default: adds a pace segment to Claude's statusLine. Off leaves it untouched. |
| Watch interval | 30 seconds to 1 hour; 60 seconds by default. |
| Low quota alert | Off, or a threshold from 1% to 100%. |
| Agents | Which supported agents the plugin manages. |

Arrows or Space change a value, `a` applies, `q` closes. `./install.sh --help`
lists the installer flags, such as `--sidebar-pacing on` and
`--statusline-pace off`.

A paced row reads `5h -6% 45 min`: the window, headroom in percentage points
against the clock, and the time left. Negative means you spend faster than the
window runs; positive means you have room. `3d2h` is one time value. A provider
without a usable reset time gets the plain percentage instead of a guess.

Claude's statusLine always keeps your own output. With StatusLine pace on, the
plugin appends the pace of the tightest window, for example `⏱ 5h ↓12%`: `↓`
means slow down, `↑` means you have room, `=` means within five points. If that
window has no usable reset time or sits in its first 5%, nothing is appended:
the plugin never paces a looser window instead.

## Data sources

| Agent | Quota source | Attribution |
| --- | --- | --- |
| Codex | Codex app-server; 5h and/or 7d | Current login in the plugin's `CODEX_HOME` |
| Grok | CLI billing endpoint; 7d or 30d | Current CLI credentials |
| Devin | CLI usage endpoint; 1d and 7d | Current CLI credentials |
| Muse Code | CLI subscription endpoint; 5h and 7d | Current CLI login; session found through Muse's session lock (Linux) |
| Cursor | CLI DashboardService usage; at, api, and 30d | CLI `auth.json`, else the macOS Keychain login from `cursor-agent login`, else `$CURSOR_STATE_DB` when the CLI has no login. Context from the session's `store.db`, cache from CLI hooks |
| Claude Code | StatusLine; 5h and 7d | The session's own observation |
| Agy / Antigravity | StatusLine; 5h, 7d, and api (the third-party pool on Gemini) | The session and an identifiable model pool |
| OpenCode | OpenCode console Go meters; the per-key endpoint as fallback | The console login OpenCode stores (it also proves a Go session without a key); the Go API key only when no console login exists |
| Pi | Canonical Codex quota | Only when the recorded account matches |
| omp | `omp usage --json --provider <id>` | The reported account that matches the session's credential pin. Several stored API keys carry no identity, so the row shows the pool: `1/2 keys usable · next 3h10m` |
| Kilo Code | Kilo Pass state (`kiloPass.getState`); 30d | The OAuth gateway login in Kilo's `auth.json`, only for a session on the Kilo Gateway |

- Quota windows keep the provider's meaning. Kilo has no 5h or 7d bucket for
  its Gateway, so a Kilo pane shows only `30d`. An account without Kilo Pass
  pays from a credit balance with no limit, so its panes show no quota.
- An OpenCode pane without a session yet shows the account's Go meters when a
  console login exists. Its first session replaces them with that backend's
  numbers, or clears them if the backend is not Go.
- Model, context, and cache come from the pane's own session. `ttl≈` estimates
  the prompt-cache lifetime; it is not a guaranteed expiry.
- For most agents the topic comes from the pane's visible screen, and the last
  topic stays when it scrolls away. Cursor and Grok use the generated session
  title; Muse uses the last prompt in its transcript.
- One background watcher serves every working agent. It debounces requests to
  one per 60 seconds and refreshes once more after a turn settles. omp keeps its
  own five-minute cache on top. Idle panes on the same verified source get the
  same reading.
- Codex, Grok, Devin, Muse, and Cursor follow the plugin's current login, not a
  separate account per pane. Claude and Agy report no serving account ID, so
  their readings never cross sessions.
- The plugin does not guess: unknown identity or model pool means no quota. A
  failed request keeps the last verified reading for the same account and never
  turns into zero usage.

## Troubleshooting

| Symptom | What to do |
| --- | --- |
| Icons are boxes or `?` | The icon font is missing, or this terminal does not map U+E1A0–U+E1B6. See [Let a coding agent finish](#let-a-coding-agent-finish), then reload the terminal. Muse's `◈` is a text mark on purpose. Nested extra tabs have no icon by design, except Codex. A yellow `?` on builds before 1.6.1 is a fixed bug: upgrade. |
| Session data is missing | Run `herdr integration status`, install what is missing, then restart the agent. |
| Claude or Agy quota is missing | Send one turn so the StatusLine reports. |
| OpenCode Go quota looks frozen | Sign in with `/connect` so a console login exists, then refresh. Without it the plugin reads the per-key endpoint, and a key that stopped serving keeps its last reading. |
| omp quota is missing | `restart pane: no omp session`: run `herdr integration install omp` (or reload the plugin; startup repairs it) and restart the pane. `first turn writes the omp session` clears by itself. Otherwise check `omp usage --json --redact --provider <id>`. |
| Devin quota is missing | Check the CLI login, and `DEVIN_CREDENTIALS_FILE` if you set it. |
| Muse quota is missing | Run `muse login`: API-key logins have no subscription quota. Check `MUSE_AUTH_PATH` if you set it. A macOS keychain login needs one approval: run `herdr-agent-usage refresh --provider muse --keychain-approve` and click **Always Allow**. |
| Cursor quota is missing or shows an old account | Run `cursor login`. On macOS run `herdr-agent-usage refresh --provider cursor --keychain-approve` and click **Always Allow**. The desktop app's token counts only when the CLI has no login and `$CURSOR_STATE_DB` is set. |
| Ghostty asks to "access data from other apps" | A Ghostty child touched Cursor's files. On macOS the plugin opens `~/.cursor` and Cursor's Application Support only when `$CURSOR_HOME`, `$CURSOR_AUTH_FILE`, or `$CURSOR_STATE_DB` is set; Cursor CLI itself may still prompt. Click **Allow**, or grant Ghostty Full Disk Access; **Don't Allow** makes later reads fail. Reload the plugin after an upgrade. |
| Cursor cache or context is missing | `cx` comes from the session's `store.db`. Cache needs the pane to reload `hooks.json` and send a turn; headless `--print` fires no hooks. |
| Rows are missing | Run the `configure` action below. |
| The meter vanishes on a narrow sidebar | Expected below about 24 columns. Widen the sidebar. |
| Meters keep the old width after a resize | Refresh with `prefix+shift+r`. |
| Cache details wrap onto two lines in `gauges` | Widen the sidebar until they fit. |

```sh
herdr plugin action invoke refresh --plugin herdr-agent-usage
herdr plugin action invoke configure --plugin herdr-agent-usage
```

## Uninstall

`./uninstall.sh` removes everything; `./uninstall.sh --agent grok` removes one
agent. It reverts only the configuration it manages and leaves your own
settings and other agents alone.

## Contributing

Development and checks: [CONTRIBUTING.md](CONTRIBUTING.md). Data handling and
vulnerability reports: [SECURITY.md](SECURITY.md). Release notes:
[CHANGELOG.md](CHANGELOG.md). Research notes: [docs/README.md](docs/README.md).

## License

[MIT](LICENSE). Not affiliated with Herdr or the AI providers it supports.
