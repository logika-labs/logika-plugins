# Logika plugins

Plugins for coding agents from [Logika](https://logika.host), observability and analytics for coding agents.

| Plugin | What it does |
|---|---|
| [logika](logika/) | Sets Logika up in a repository: installs the `logika` CLI, signs in, initializes the repository and instruments it |

## Install

Claude Code:

```
/plugin marketplace add logika-labs/logika-plugins
/plugin install logika@logika
```

Antigravity (`agy`):

```
agy plugin install https://github.com/logika-labs/logika-plugins/tree/main/logika
```

Cursor: install Logika from the marketplace, or add this repository as a team marketplace (`.cursor-plugin/marketplace.json` lists the plugin).

Any agent that reads skills:

```
npx skills add logika-labs/logika-plugins
```

This repository is published from the plugins folder of Logika's main repository; changes are made there.
