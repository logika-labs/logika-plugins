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
2. **Sign in** unless the `.env` at the root already holds `LOGIKA_TOKEN`: run `logika login`. It opens the console in the user's browser, where they sign in: to the project `logika.json` names, when it names one, else to one they pick (signing up made them a Demo project) or create; it then writes the token to `.env` (kept out of git) and installs Logika Monitor, the background program that wakes their coding agent when production needs it. Tell the user to finish in the browser and give them the link it prints in case none opened. It waits up to 10 minutes, so let the command run that long. When it says no browser may have opened (you run in a sandbox, over SSH or without a display), give the user the link it printed, ask them to open it and sign in, and keep the command running until it finishes. If you cannot keep a command running that long, ask the user to run `logika login` in a terminal in this repository themselves and to tell you when it has finished.
3. **Initialize:** run `logika init`. It writes `logika.json`, a section in `AGENTS.md`, hooks and skills for the coding agents it finds, `.gitignore` lines, and sets up nock, which needs Python 3.12 or newer and uv: when it says one is missing, offer to install it and run `logika init` again. Tell the user what it added.
4. **Instrument:** follow nock's `logika-instrument` skill, which `logika init` set up with nock (its `SKILL.md` under `.claude/skills/logika-instrument/` or `.agents/skills/logika-instrument/`), and do what it says.

More projects, and moving a project to another plan, are the user's to do in the console (Add project; the project's Settings); this skill never creates or changes one.

An exit code of 42 is the environment's fault (no token, no network): fix it or tell the user, and never change their code for it.
