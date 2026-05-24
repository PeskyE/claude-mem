# Claude-Mem: AI Development Instructions

Claude-mem is a Claude Code plugin providing persistent memory across sessions. It captures tool usage, compresses observations using the Claude Agent SDK, and injects relevant context into future sessions.

## Architecture

**6 Lifecycle Hooks**: Setup → SessionStart → UserPromptSubmit → PreToolUse (Read) → PostToolUse → Stop

**Hooks** - Entries in `plugin/hooks/hooks.json` dispatch to the unified worker (`plugin/scripts/worker-service.cjs`, built from `src/services/worker-service.ts` via `scripts/build-hooks.js`) through `bun-runner.js`, invoking subcommands like `context`, `session-init`, `observation`, `file-context`, and `summarize`. The Setup-phase `version-check.js` is the only standalone hook script.

**Worker Service** (`src/services/worker-service.ts`) - Express API on the per-user worker port (default `37700 + (uid % 100)`, configurable via `CLAUDE_MEM_WORKER_PORT`), Bun-managed, handles AI processing asynchronously

**Database** (`src/services/sqlite/`) - SQLite3 at `~/.claude-mem/claude-mem.db`

**Search Skill** (`plugin/skills/mem-search/SKILL.md`) - HTTP API for searching past work, auto-invoked when users ask about history

**Planning Skill** (`plugin/skills/make-plan/SKILL.md`) - Orchestrator instructions for creating phased implementation plans with documentation discovery

**Execution Skill** (`plugin/skills/do/SKILL.md`) - Orchestrator instructions for executing phased plans using subagents

**Chroma** (`src/services/sync/ChromaSync.ts`) - Vector embeddings for semantic search

**Viewer UI** (`src/ui/viewer/`) - React interface served by the worker on its configured port (default `http://127.0.0.1:<worker-port>`), built to `plugin/ui/viewer.html`

## Privacy Tags
- `<private>content</private>` - User-level privacy control (manual, prevents storage)

**Implementation**: Tag stripping happens at hook layer (edge processing) before data reaches worker/database. See `src/utils/tag-stripping.ts` for shared utilities.

## Build Commands

```bash
npm run build-and-sync        # Build, sync to marketplace, restart worker
```

## Configuration

Settings are managed in `~/.claude-mem/settings.json`. The file is auto-created with defaults on first run.

## Multi-account

Claude-mem supports running multiple isolated profiles on the same machine (e.g. work vs personal accounts) via environment variables. No CLI subcommand needed — set the env vars in the shell where you run Claude Code.

- **Switch profiles per shell:** Set `CLAUDE_MEM_DATA_DIR=<path>` and every claude-mem path (database, chroma, logs, settings.json, worker.pid, transcripts config) derives from it. Example:

  ```bash
  export CLAUDE_MEM_DATA_DIR="$HOME/.claude-mem-work"
  ```

- **Port collisions are auto-handled:** The default worker port is `37700 + (uid % 100)`, so two different OS users on the same box get different ports for free. If you want fixed ports per profile (e.g. you run two profiles as the same UID), set `CLAUDE_MEM_WORKER_PORT` too:

  ```bash
  export CLAUDE_MEM_WORKER_PORT=37800
  ```

- **All paths and ports derive from these two env vars.** Hooks, npx-cli (`install`/`uninstall`/`start`/`search`), the OpenCode plugin, the OpenClaw installer, and the timeline-report skill all honor them. The settings file itself lives at `$CLAUDE_MEM_DATA_DIR/settings.json`.

- See `src/shared/SettingsDefaultsManager.ts` for the canonical port/data-dir defaults and `plugin/skills/timeline-report/SKILL.md` for the shell snippet that resolves the port for arbitrary skills.

## File Locations

- **Source**: `<project-root>/src/`
- **Built Plugin**: `<project-root>/plugin/`
- **Installed Plugin**: `~/.claude/plugins/marketplaces/thedotmack/`
- **Database**: `~/.claude-mem/claude-mem.db`
- **Chroma**: `~/.claude-mem/chroma/`

## Exit Code Strategy

Claude-mem hooks use specific exit codes per Claude Code's hook contract:

- **Exit 0**: Success or graceful shutdown (Windows Terminal closes tabs)
- **Exit 1**: Non-blocking error (stderr shown to user, continues)
- **Exit 2**: Blocking error (stderr fed to Claude for processing)

**Philosophy**: Worker/hook errors exit with code 0 to prevent Windows Terminal tab accumulation. The wrapper/plugin layer handles restart logic. ERROR-level logging is maintained for diagnostics.

## Requirements

- **Bun** (all platforms - auto-installed if missing)
- **uv** (all platforms - auto-installed if missing, provides Python for Chroma)
- Node.js

## Documentation

**Public Docs**: https://docs.claude-mem.ai (Mintlify)
**Source**: `docs/public/` - MDX files, edit `docs.json` for navigation
**Deploy**: Auto-deploys from GitHub on push to main

## Pro Features Architecture

Claude-mem is designed with a clean separation between open-source core functionality and optional Pro features.

**Open-Source Core** (this repository):

- All local worker HTTP API endpoints (per-user port — see Architecture above) remain fully open and accessible
- Pro features are headless - no proprietary UI elements in this codebase
- Pro integration points are minimal: settings for license keys, tunnel provisioning logic
- The architecture ensures Pro features extend rather than replace core functionality

**Pro Features** (coming soon, external):

- Enhanced UI (Memory Stream) connects to the same local worker endpoints as the open viewer
- Additional features like advanced filtering, timeline scrubbing, and search tools
- Access gated by license validation, not by modifying core endpoints
- Users without Pro licenses continue using the full open-source viewer UI without limitation

This architecture preserves the open-source nature of the project while enabling sustainable development through optional paid features.

## Important

No need to edit the changelog ever, it's generated automatically.

## Daily Maintenance

Run a daily version check across all package manifests and upgrade every dependency to its latest version — including major version bumps. Staying on the latest is the goal; do not skip majors.

- Check `package.json` (root) and all nested `package.json` files (e.g. `plugin/`, `openclaw/`) for outdated dependencies via `npm outdated`.
- Upgrade every package to `latest` (use `npm install <pkg>@latest` for each, or `npx npm-check-updates -u && npm install`). Bump majors too.
- Run `npm audit fix` to resolve advisories.
- After upgrades, run `npm run build-and-sync` and verify the worker starts and tests pass. Fix any breakage caused by major bumps in the same change.
- Commit the updated `package.json` and `package-lock.json` files.


---

## REUSE-FIRST DISCOVERY GATE

Before writing any new code, workflow, automation, agent, integration, dashboard, scraper, generator, prompt system, SaaS component, or repo update, you MUST complete a reuse-first discovery pass and present the result to the user. **Do not start building until the gate has been cleared.**

### When this rule fires

Applies to anything that could plausibly already exist as a maintained open-source or commercial component:
- Custom features, tools, scripts, CLIs
- Workflow / automation designs (n8n, GitHub Actions, cron, Zapier)
- AI agent designs (sub-agents, skills, orchestrators, eval harnesses)
- SaaS / API integration code
- Dashboards, scrapers, generators, parsers, RAG pipelines
- Prompt systems, prompt libraries, prompt-eval scaffolding
- Repo scaffolding, starter templates, dev tooling

Does NOT apply to: trivial one-line edits, bug fixes in existing code, config tweaks, or work explicitly scoped by the user as "from scratch / no dependencies."

### Required search scope

Before writing code, search at minimum (skip a source only if you state out loud why it's not relevant):

- **GitHub** — repo search, topic search, awesome-lists, gists
- **Hugging Face** — models, datasets, spaces (for any ML/AI work)
- **npm** (Node) / **PyPI** (Python) / **crates.io** (Rust) — packages
- **Docker Hub** — pre-built images
- **n8n template library** — for workflow automation
- **MCP server registries** — modelcontextprotocol.io, awesome-mcp lists, Claude Code marketplace
- **Claude / ClawHub skill or agent resources** — if present in this repo or its referenced docs
- **Official vendor docs** — when integrating a specific API/service
- **Awesome-\* lists and starter kits** for the relevant domain

If a search dimension is impossible in the current environment (no web access, sandboxed, MCP server down), say so explicitly. Do not silently skip.

### Required output before any code is written

Produce these five fields, in this order, then STOP. Do not write code until the user has reviewed and approved them.

1. **Interpreted goal** — one sentence: what the user actually wants accomplished. Restate so they can correct any misreads.
2. **Contained build boundary** — what is IN scope and what is explicitly OUT of scope for this task. Prevents scope creep.
3. **Best existing options** — top 2–4 maintained candidates discovered, each with: name, link, last-updated / maintenance signal, license, what it gives you, what it does not.
4. **Build-vs-borrow recommendation** — pick exactly one: (a) use option X as-is, (b) fork / wrap option X, (c) compose multiple options, or (d) build from scratch — and **why**. Building from scratch requires explicit justification (no maintained option, licensing blocker, performance ceiling, etc.).
5. **One concrete next step** — the single smallest action that moves the chosen path forward. Not a plan, not a phased roadmap. One step.

### Trigger

The user can invoke this gate at any time by typing any of: `/reuse-first`, `/repo-scan`, `/dont-reinvent`. The agent should also self-trigger the gate whenever it detects it is about to begin a buildable task that fits the scope above.

### Failure mode to avoid

Do not produce vague reuse summaries ("there are probably libraries for this"). Either name specific maintained projects with links, or explicitly say no maintained option was found and why a build is warranted. The whole point of the gate is to stop reinventing — vague is the same as skipping.
