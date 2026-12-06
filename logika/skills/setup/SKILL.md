---
name: setup
description: Set up Logika in this repository - install the logika CLI, sign in, initialize the repository and instrument it. Use when the user asks to set up, install, add or try Logika, or to start production monitoring, error tracking or product analytics for this code with Logika.
---

Logika is observability and analytics for coding agents: the code logs its work as OpenTelemetry spans declared in `logika.json`, Logika judges production against it, and what goes wrong comes back to the user's coding agent to fix. Setting it up takes four steps, at the repository's root.

1. **Install the CLI** unless `logika --version` already runs. Tell the user you are installing the `logika` command line, then use the first that fits this machine:
   - `brew` on PATH: `brew install logika-labs/tap/logika`
   - macOS or Linux: `curl -fsSL https://logika.host/install.sh | sh`
   - Windows: `powershell -ExecutionPolicy Bypass -c "irm https://logika.host/install.ps1 | iex"`

   The installer says where it put `logika`; if this shell does not find it yet, call it by that path. Check `logika --version` runs.
2. **Sign in** unless the `.env` at the root already holds `LOGIKA_TOKEN`: run `logika login`. It opens the console in the user's browser, where they sign in and pick or create a project; it then writes the token to `.env` (kept out of git) and installs Logika Monitor, the background program that wakes their coding agent when production needs it. Tell the user to finish in the browser and give them the link it prints in case none opened. It waits up to 10 minutes, so let the command run that long. Where no browser on the user's machine can be opened from here (a remote or sandboxed session), ask the user to run `logika login` in a terminal in this repository themselves and to tell you when it has finished.
3. **Initialize:** run `logika init`. It writes `logika.json`, a section in `AGENTS.md`, hooks and skills for the coding agents it finds, `.gitignore` lines, and sets up nock, which needs Python 3.12 or newer and uv: when it says one is missing, offer to install it and run `logika init` again. Tell the user what it added.
4. **Instrument:** run `logika docs adopt` and do what it says.

An exit code of 42 is the environment's fault (no token, no network): fix it or tell the user, and never change their code for it.
