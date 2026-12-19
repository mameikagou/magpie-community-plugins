# Quota Feed for Magpie

English · [简体中文](README.zh-CN.md)

Show remaining quotas and reset times in Magpie’s **Allowances** panel. Read a local JSON file, run a command that prints JSON, or use the Antigravity, Claude and Codex presets.

Each source has its own card, optional icon and on/off switch. The plugin registers no models, proxies no inference requests and has no runtime dependencies. For CLI sources, it uses the existing sign-in and never reads the system keychain or OAuth tokens itself.

## Install

Install on macOS or Linux. No build or dependency installation is needed.

```sh
magpie plugin add github:huipengcheng/magpie-quota-feed
```

To update Quota Feed, open **Plugins → Installed** and click **Update** on its row when available. The terminal command `magpie plugin update` updates all plugins.

For development, you can install a local checkout instead.

```sh
git clone https://github.com/huipengcheng/magpie-quota-feed.git
cd magpie-quota-feed
magpie plugin add "$PWD"
```

Keep this directory in place. Magpie loads the plugin from it.

## Add a source

**A fresh install starts empty.** The plugin runs no quota commands until you add a source. In Magpie’s sidebar, open **Plugins → Quota Feed** and click **Add source**.

| Source | What to do |
| --- | --- |
| Antigravity | Click the preset. Requires an installed, signed-in `agy`. |
| Claude | Choose the executable and save. Requires [Claude Code](#claude-code) signed in to a supported subscription. |
| Codex | Click the preset. Requires Codex CLI (`codex`) signed in with ChatGPT. |
| Custom command | Enter a display name, an executable and one argument per line. For example, enter `my-quota` as the executable and `--json` as the argument. |
| Local file | Enter a display name and a JSON file path such as `~/.cache/my-app/quota.json`. |

For Claude Code without background CLI queries, [read a local status line snapshot](#read-the-status-line). Upgrading disables the old Claude preset.

Saving an enabled source connects it automatically. If an executable is missing, install it or correct the path and click **Retry**. Quota Feed uses the CLI’s existing session.

**Before updating or syncing**, review your enabled sources. Magpie can run their commands and read their files on every synced computer, including sources that previously waited for approval. Turn off any source you do not want to run.

**Enabled** means Magpie recognizes the source. Check **Allowances** for the first reading or a query error. Use the switch to pause or resume checks. **Edit** changes the name, icon or custom source details. **Remove** leaves the original command or file intact.

Magpie calls each quota source a **Provider**. **Serves** lists the sources registered by this plugin. **Signed in** refers to Magpie’s local activation record. It does not verify your CLI session. **No models exposed** is expected for a quota-only plugin. After you turn off or remove the last source, some versions retain an inactive entry that cannot query usage.

## Refresh intervals

Choose **Edit → Refresh interval** for each source. The Claude preset defaults to **Random · 5–15 minutes**, including when you change its executable. Each successful query picks a new whole-minute interval. Magpie requests during that interval reuse the reading. Other sources, including custom commands and local files, default to **Follow Magpie**, which checks the source on each request.

You can also choose a fixed interval of 5, 15, 30 or 60 minutes. A quota window reset ends the interval early. Quota Feed waits for Magpie’s next request to check again. It starts no timer.

To skip the cache for a single reading, click **Refresh now** on the allowance card. This [card action](https://usemagpie.ai/docs/plugins#card-actions) appears for cached sources on supported Magpie versions. For example, to refresh Claude from a terminal, run `magpie quota action claude-local refresh-now`.

Older versions such as Magpie 0.1.5124 send the same request for scheduled checks and the standard refresh button. To bypass Quota Feed’s cache for one CLI invocation, use the source ID in both places below. Magpie still enforces its own 30-second minimum between refreshes on that version.

```sh
QUOTA_FEED_REFRESH=claude-local magpie quota refresh claude-local --json
```

If a source reports a rate limit (HTTP 429), even manual refreshes wait. The first pause lasts the configured interval or 5 minutes, whichever is longer. Each further rate limit doubles the pause up to 60 minutes. A successful reading clears it.

## Preset requirements

### Antigravity

Sign in with `agy login` if needed. Check that your CLI supports `agy usage --output-format json`. The preset runs only that command.

Set `AGY_BIN` to override the executable. Otherwise the plugin checks `~/.local/bin/agy`, `/opt/homebrew/bin/agy`, `/usr/local/bin/agy`, then `PATH`. It groups quota windows by model pool and skips disabled or unmeasured buckets.

### Codex

Sign in with your ChatGPT account using `codex login` if needed. For a fresh reading, Quota Feed starts `codex app-server --listen stdio://`, sends [`account/rateLimits/read`](https://developers.openai.com/codex/app-server/) over standard input and closes the connection after the response. It opens no listening port, creates no thread and sends no prompt.

The card shows the plan, quota windows, reset times and credit balance when available. Window lengths come from Codex. Accounts with only a weekly limit show only that window. Additional limits appear under their own pool names.

Set `CODEX_BIN` to override the executable. Otherwise the plugin checks `~/.local/bin/codex`, `/opt/homebrew/bin/codex`, `/usr/local/bin/codex`, then `PATH`.

After adding the Codex preset, you can also refresh it in a terminal with `magpie quota refresh codex-local --json`. Quota Feed handles the protocol. You only need to enter the executable name or path if you want to override it.

### Change a preset command

Under **Edit → Executable**, set a command name or path. Clear it to restore the preset default. The replacement must accept the preset arguments and, for Codex, support the app server over standard input and output.

## Claude Code

### Query the CLI

1. Select **Add source → Claude**. Leave **Executable** set to `claude` or enter a compatible wrapper such as `claude-cage-auto`. Use only the executable name or path. The preset supplies the arguments and Claude icon.
2. Click **Save**. Check **Allowances** for the first reading. You can change the executable under **Edit**.
3. Magpie may refresh in the background. The default [refresh interval](#refresh-intervals) uses the same 5–15 minute range as Magpie’s built-in Claude integration. Quota Feed does not inspect Claude sessions for recent activity, so a check can run while Claude Code is idle. Turn off the source to stop checks.

The preset runs the built-in [`/usage` command](https://code.claude.com/docs/en/commands) with [customizations disabled](https://code.claude.com/docs/en/cli-reference). Use a recent CLI or a wrapper that accepts these flags, including the empty argument after `--tools`.

```sh
claude -p /usage --output-format json --verbose --no-session-persistence --safe-mode --tools "" --strict-mcp-config
```

The parser uses structured `usage_report` readings when available and fills gaps from English text. It rejects results reporting model turns, tokens or cost. This check happens after execution. Use a trusted executable. The preset never sends SDK control requests or reads OAuth credentials. To override the default binary locally, set `CLAUDE_BIN` in Magpie’s environment.

The old Claude preset is inactive, including previously configured wrappers. Remove the old row or choose **Set up custom command** to review your own executable and arguments. Saving the replacement enables it automatically.

### Read the status line

Claude Code can pass subscription limits to a [status line command](https://code.claude.com/docs/en/statusline#rate-limit-usage) during normal interactive use. This optional setup makes no additional Claude requests. It never reads credentials, starts Claude or edits your settings.

1. Save [claude-statusline.mjs](examples/claude-statusline.mjs) in `~/.claude/`. This standalone example requires Node.js.
2. If you have no status line, merge the following entry into `~/.claude/settings.json`. If you already have a status line script, keep it and pass a copy of its stdin to the example instead. In a shell script that already stores the JSON in `input`, add `printf '%s' "$input" | node "$HOME/.claude/claude-statusline.mjs" >/dev/null`.
3. After Claude Code updates the status line, choose **Add source → Local file**. Enter `Claude`, path `~/.cache/magpie-quota-feed/claude.json`, **Output format → Claude JSON** and **Icon → Claude**. Click **Save**.

```json
{
  "statusLine": {
    "type": "command",
    "command": "node ~/.claude/claude-statusline.mjs"
  }
}
```

The example shows usage in the terminal and saves only the 5-hour and 7-day percentages and reset times. Supported subscriptions supply these fields after the first API response. The last snapshot can be stale between sessions. Missing readings clear the file's quota data and expired windows disappear on refresh. Turning off the Magpie source stops file reads. Remove the example from your status line to stop writes.

### Use your own command

If a wrapper takes different flags, select **Custom command**, enter a trusted executable and supply its documented arguments, one per line. For example, if your own `claude-cage-auto` wrapper emits a JSON object with English `/usage` text in `result`, choose **Claude JSON**. A wrapper can also print an SDK usage result with `rate_limits_available` and `rate_limits` directly as **Claude JSON**. For a wrapper returning Magpie windows, select **Magpie JSON**. Set **Icon → Claude** independently. Custom commands receive only the arguments you supply. Review [Anthropic’s credential rules](https://code.claude.com/docs/en/legal-and-compliance#authentication-and-credential-use) before enabling third-party software.

## Custom commands and files

To try the [demo](examples/quota.js), enter `node` as the executable and the absolute path to the script as the only argument. It needs no account and reports 25% used, resetting at midnight UTC. Magpie should show **75% remaining**.

A desktop app, background service or scheduled task can write a JSON file. By default, Magpie reads the file on each refresh without starting another process.

Use a regular file up to 1 MiB. The plugin rejects symlinks at the file path. Have the writer replace the file atomically and keep it up to date. The plugin shows the last snapshot even if the writer stops. Prefer an absolute `resetsAt`. A relative `resetSecs` counts from the file’s modification time. For an HTTP API, an external task can save its response in this format.

### Output format

**Magpie JSON** works for any service. For example, `{"windows":[{"name":"Daily","used":25}]}` shows 75% remaining. **Antigravity JSON**, **Claude JSON** and **Codex JSON** accept their respective source formats. For other JSON layouts, plain text, or commands that need a pipeline, use a script to convert the result. Enter just the program name or path in **Executable**. Put each argument on a separate line.

For **Magpie JSON**, store one [Magpie usage object](https://usemagpie.ai/docs/plugins#usage) in the file. A command should print the same object to stdout and exit with code 0. Send diagnostics to stderr. Combined output is limited to 1 MiB.

```json
{
  "plan": "Pro",
  "windows": [
    { "name": "5 hours", "used": 32, "span": 18000, "resetSecs": 7200 },
    { "name": "7 days", "used": 68, "span": 604800, "resetsAt": "2027-01-01T12:00:00Z" }
  ]
}
```

- `used` is the percentage **already spent**. A value of 32 means 68% remains. You can also report `amount` with `limit`, a numeric window `balance`, or a text-only `display`.
- `span` and `resetSecs` are in seconds. For `resetsAt`, use an ISO 8601 timestamp with a time zone or a Unix timestamp in seconds or milliseconds.
- For a balance alone, return `{"balance":"$12.40"}`. For a message safe to show on the card, return `{"error":"Sign in to the CLI","windows":[]}`. A nonzero exit produces a generic error without exposing raw output.

## Advanced source options

Magpie stores `options.sources` in the plugin’s entry in `~/.config/magpie/plugins.json` or `$XDG_CONFIG_HOME/magpie/plugins.json`. The settings page manages this array and generates IDs and activation markers automatically. Keep these fields when editing settings by hand. For a manually defined source without an activation marker, open **Edit** and click **Save** to let the page manage it. The plugin supports up to **16 sources**, one per exported [Magpie plugin function](https://usemagpie.ai/docs/plugins#package).

| Field | Meaning |
| --- | --- |
| `enabled` | Set to `false` to pause checks. Defaults to true. |
| `preset` | Optional. Use `agy`, `claude-code` or `codex` to start with a built-in configuration. |
| `file` | Absolute or `~/` path to a JSON snapshot. Use it without `preset`, `command`, `args` or `timeoutMs`. |
| `command` | Required without a preset or file. Use an absolute path, a `~/` path or an executable name on `PATH`. |
| `args` | Array of literal strings. Replaces all preset arguments. No shell expansion. |
| `id` | Stable, unique provider ID. Use 1–64 lowercase ASCII letters, digits, hyphens or underscores, starting with a letter or digit. For manual entries, IDs default to a slug of the name. Set one explicitly for non-Latin names. Avoid existing Magpie IDs. |
| `name` | Card title. Defaults to the preset name, explicit ID, executable filename or snapshot filename without the .json suffix. |
| `parser` | Commands and files without presets default to `json`. Choose `agy`, `claude` or `codex` to parse a matching JSON format. For `codex`, supply the JSON result object with `rateLimits` and optional `rateLimitsByLimitId`. Only the Codex preset performs the RPC handshake. |
| `icon` | Built-in `antigravity`, `claude`, `codex`, `deepseek` or `openai`, an HTTPS URL, an image data URI or a local PNG/SVG path (absolute or `~/`). The final URI must fit in 1 MiB. |
| `refreshMinutes` | The `claude-code` preset alone supports and defaults to `"random"` (5–15 minutes). Other sources default to `0` (Follow Magpie). All sources accept `0`, `5`, `15`, `30` or `60`. |
| `timeoutMs` | Default 25000. Accepts integers from 1 to 120000. Magpie can cancel a query earlier. |

## Local data and sync

Commands run with your user permissions and can have side effects. Use only trusted, read-only programs. Keep secrets out of plugin options, arguments and output. The plugin passes arguments directly, but an interpreter you select can still execute scripts.

Each computer needs its own executables, CLI sessions and files. Magpie can sync the settings. A synced command runs using the path and environment on that computer. Protect your synced settings and executables.

Quota Feed stores source state under `$XDG_STATE_HOME/magpie-quota-feed/` (default `~/.local/state/magpie-quota-feed/`). Existing installations keep their original state directory. The `usage/` subdirectory holds local rate-limit delays and cached card fields, which can include the account name and balance. Quota Feed omits raw command output and arguments. Turning off or removing a source in the settings page clears its entry.

## Development

Run these checks from a checkout with Node.js and Magpie installed.

```sh
npm test
npm run test:magpie
npm pack --dry-run
```

The integration test uses a temporary home directory, three simulated CLIs, a simulated Claude Code status line, a JSON snapshot and the demo script. Magpie may download Bun. The test does not use live subscriptions. For a live check, compare the icon, title, plan, remaining percentages and reset times in Allowances with the CLI output.

Brand icons come from [Lobe Icons](https://github.com/lobehub/lobe-icons), `@lobehub/icons-static-svg` 1.107.0, under the [included MIT license](assets/LICENSE.lobe-icons). Brand names belong to their respective owners.
