---
name: opencode-acp-subagent
description: "Spawn and manage OpenCode as an ACP subagent for coding tasks. Use when delegating coding work to OpenCode, spawning coding subagents via ACP, fixing ACP backend errors like timeout or config key issues, or managing OpenCode sessions. Triggers: opencode, coding agent, acp subagent, spawn opencode, ACP error, does not accept config key timeout."
---

# OpenCode ACP Subagent

Spawn OpenCode as a coding subagent via OpenClaw's ACP backend (acpx plugin).

## Prerequisites

Verify these exist in config before spawning:

- `plugins.entries.acpx.enabled: true`
- `acp.enabled: true`
- `acp.allowedAgents` includes `"opencode"`
- `agents.list` includes an entry for `"opencode"` with `model: "opencode/*"`

## Spawning — Rules

**CRITICAL: Never pass `runTimeoutSeconds` to `sessions_spawn`.**

OpenCode's ACP backend does not advertise `timeout` as a config option key.
Passing `runTimeoutSeconds` causes:
```
AcpRuntimeError: ACP backend "acpx" does not accept config key "timeout".
code=ACP_BACKEND_UNSUPPORTED_CONTROL
```

### Correct spawn pattern

```js
sessions_spawn({
  runtime: "acp",
  agentId: "opencode",
  task: "<clear coding task with scope, files, and expected output>",
  mode: "run",           // one-shot; use "session" for persistent
})
```

Then wait with `sessions_yield()` and check completion events.

### Wrong — causes ACP_BACKEND_UNSUPPORTED_CONTROL

```js
sessions_spawn({
  runtime: "acp",
  agentId: "opencode",
  task: "...",
  runTimeoutSeconds: 90,  // ❌ DO NOT INCLUDE — breaks ACP handshake
  mode: "run",
})
```

## Available Models

OpenCode is configured with these models (all free tier):
- `opencode/big-pickle`
- `opencode/deepseek-v4-flash-free`
- `opencode/minimax-m2.5-free`
- `opencode/nemotron-3-super-free`

Model is selected automatically from the `opencode/*` pattern.

## Available Tools & Skills

OpenCode has access to:

### Native tools
- bash, read, write, edit, glob, grep
- ast_grep_search, ast_grep_replace
- webfetch, websearch
- subtask

### Installed skills
- **Firecrawl** (28+ skills): crawl, scrape, search, qa, map, download, interact, workflows, agent, competitive-intel, lead-gen, knowledge-base, seo-audit, etc.
- **Agent Browser**: browser automation
- **OpenCode built-in**: clonedeps, codemap, simplify
- **stop-slop**: quality guardrails

### MCP Servers
No MCP servers configured by default. The `oh-my-opencode-slim` preset references:
- Orchestrator agent: all tools except context7
- Librarian agent: websearch, context7, grep_app

## Working Directory

Configured to `/projects`. All file operations resolve relative to this path.

## Common Errors

### ACP_BACKEND_UNSUPPORTED_CONTROL: "does not accept config key timeout"

**Cause:** `runTimeoutSeconds` passed to `sessions_spawn`.
**Fix:** Remove `runTimeoutSeconds` from spawn params.

### ACP backend not found / not healthy

**Cause:** acpx plugin disabled or not installed.
**Fix:**
```bash
openclaw plugins install @openclaw/acpx
openclaw config set plugins.entries.acpx.enabled true
```

### Config cache stale after edit

**Cause:** Gateway caches config; hot-reload may not refresh plugins.
**Fix:** Send SIGUSR2 to PID 1 (in container): `kill -USR2 1`
Or restart: `gateway action=restart`

### Permission denied on file writes

**Cause:** `nonInteractivePermissions: "fail"` blocks write/exec in non-interactive mode.
**Fix:** Use `permissionMode: "approve-all"` in acpx config.

## Workflow for Coding Tasks

1. Receive coding request from user
2. Formulate clear task description with:
   - What to build or fix
   - File paths and scope
   - Expected output format
   - Any constraints like frameworks or patterns
3. Spawn OpenCode via ACP (no timeout!)
4. Wait for completion event
5. Deliver results to user, including any files created/modified

## For persistent sessions (multi-turn coding)

```js
sessions_spawn({
  runtime: "acp",
  agentId: "opencode",
  task: "<initial task>",
  mode: "session",
  thread: true,  // binds to Discord thread
})
```

Follow-up messages in the thread continue the same OpenCode session.
