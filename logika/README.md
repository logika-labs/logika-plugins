# Logika

![Logika](assets/logo.png)

[Logika](https://logika.host) is observability and analytics for coding agents. Your code logs its work as OpenTelemetry spans declared in a ledger, `logika.json`; Logika judges production against it and raises what goes wrong into a queue your own coding agent works through.

This plugin sets Logika up in the repository you are working in. It has one skill, **setup** (`/logika:setup` in Claude Code, `/setup` in Antigravity), which you can also start by asking your agent to "set up Logika in this repository". It has no hooks, MCP servers, rules or commands of its own. The same plugin works in Claude Code, Codex, Cursor and Antigravity: each reads its own manifest (`.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/`, `.antigravity-plugin/`) and the one skill.

## Install

In Claude Code:

```
/plugin marketplace add logika-labs/logika-plugins
/plugin install logika@logika
```

In Antigravity (`agy`):

```
agy plugin install https://github.com/logika-labs/logika-plugins/tree/main/logika
```

In Cursor, install Logika from the marketplace (Customize, then Plugins), or add this repository as a team marketplace.

Any agent that reads skills: `npx skills add logika-labs/logika-plugins`.

## What the skill does

1. **Installs the `logika` CLI** if it is not on the machine, the first way that fits: `brew install logika-labs/tap/logika`; on macOS and Linux otherwise, `curl -fsSL https://logika.host/install.sh | sh`; on Windows, `irm https://logika.host/install.ps1 | iex`. The installers download the release binary for the platform from [logika-labs/homebrew-tap](https://github.com/logika-labs/homebrew-tap/releases) on GitHub and check its checksum.
2. **Signs you in** with `logika login`, which opens the Logika console (app.logika.host) in your browser, where you sign in with Google or GitHub: to the project the repository's `logika.json` names, else to one you pick (signing up gives you a Demo project) or create. The CLI writes the project's token to the repository's `.env` (and adds `.env` to `.gitignore`), and installs Logika Monitor, a background program that wakes your coding agent on this machine when production needs it; you pause or remove it from its menu.
3. **Initializes the repository** with `logika init`: it writes `logika.json`, a section in `AGENTS.md`, hooks and skills for the coding agents it finds (Claude Code, Codex, Cursor, Antigravity), and `.gitignore` lines, and sets up [nock](https://nock.dev) with `uvx nock@latest init`, which fetches nock from PyPI.
4. **Instruments the code** by following nock's `logika-instrument` skill, which `logika init` set up.

## What leaves your machine

The plugin itself sends nothing. The `logika` CLI talks to Logika's API (api.logika.host) with your token, and once instrumented your application sends its spans to Logika. What Logika collects and keeps is in the [privacy policy](https://logika.host/privacy/); the [terms](https://logika.host/terms/) cover the service. The CLI's commands are documented at [logika.host/docs/cli](https://logika.host/docs/cli/).

## Support

Write to support@logika.host, or see [troubleshooting](https://logika.host/docs/troubleshooting/).
