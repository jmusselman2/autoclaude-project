# Auto Claude: Capabilities & Limitations Reference

A comprehensive reference for what Auto Claude can and cannot do.

---

## Table of Contents

- [Core Tools](#core-tools)
- [Agent Types](#agent-types)
- [Multi-Agent Workflows](#multi-agent-workflows)
- [MCP Integrations](#mcp-integrations)
- [Skills & Slash Commands](#skills--slash-commands)
- [Environment Capabilities](#environment-capabilities)
- [External Integrations](#external-integrations)
- [Limitations](#limitations)

---

## Core Tools

Auto Claude has access to the following built-in tools:

| Tool | Description |
|------|-------------|
| **Read** | Read files from the filesystem. Supports text files, images (PNG, JPG), PDFs (with page ranges), and Jupyter notebooks. |
| **Write** | Create new files or completely overwrite existing ones. |
| **Edit** | Make targeted string replacements in existing files. Supports `replace_all` for bulk renames. |
| **Grep** | Content search powered by ripgrep. Supports regex, glob/type filters, multiline matching, and multiple output modes (`content`, `files_with_matches`, `count`). |
| **Glob** | Fast file pattern matching (e.g., `**/*.ts`). Returns paths sorted by modification time. |
| **Bash** | Execute commands in Git Bash (POSIX sh) on Windows. Supports background execution, timeouts up to 10 minutes (foreground) or 2 hours (background). |
| **PowerShell** | Execute commands in PowerShell 7+. Same timeout and background capabilities as Bash. |
| **Agent** | Launch specialized subagents for complex or parallel tasks. Supports forking (inherits conversation context), worktree isolation, and background execution. |
| **Workflow** | Orchestrate multi-agent workflows with deterministic scripts. Supports `agent()`, `parallel()`, `pipeline()`, and `phase()` primitives. |
| **WebSearch** | Web search with `standard` (quick) and `extended` (thorough) modes. *(Deferred tool — loaded on demand.)* |
| **Monitor** | Stream stdout from a background process as notifications. *(Deferred tool.)* |
| **TaskCreate/TaskGet/TaskList/TaskStop/TaskUpdate** | Manage background tasks. *(Deferred tools.)* |
| **SendMessage** | Send messages to running subagents or other Claude sessions. |
| **ListAgents** | List addressable agents, teammates, and other Claude sessions. |
| **ScheduleWakeup** | Schedule timed wakeups for `/loop` dynamic mode. |
| **ReportFindings** | Report structured code-review findings for UI rendering. |
| **ToolSearch** | Load schemas for deferred tools on demand. |
| **Skill** | Invoke packaged skill instructions (see [Skills](#skills--slash-commands)). |
| **NotebookEdit** | Edit Jupyter notebook cells. *(Deferred tool.)* |
| **CronCreate/CronDelete/CronList** | Manage cron-scheduled tasks. *(Deferred tools.)* |
| **PushNotification** | Send push notifications. *(Deferred tool.)* |

---

## Agent Types

Specialized agents can be launched via the `Agent` tool:

| Agent | Purpose | Notes |
|-------|---------|-------|
| **claude** | General catch-all agent. Default when no type specified. | Full tool access. |
| **Explore** | Fast read-only search agent for locating code. | No write tools. Best for "where is X defined?" queries. Not for review or analysis. |
| **Plan** | Software architect agent for designing implementation plans. | No write tools. Returns step-by-step plans with architectural trade-offs. |
| **general-purpose** | Multi-step research and task execution. | Full tool access. Good for uncertain searches. |
| **web-fetch** | Fetch and read web pages/URLs. | Stands in for a WebFetch tool. Pages cached 15 min. Fails on authenticated/private URLs. |
| **statusline-setup** | Configure Claude Code status line settings. | Read and Edit tools only. |

### Agent Execution Modes

- **Background (default):** Agent runs in background; completion notification sent automatically.
- **Foreground:** Set `run_in_background: false` when the next action depends on the result.
- **Fork (`subagent_type: "fork"`):** Inherits full conversation context. Shares prompt cache. Best for open-ended questions or parallel independent research.
- **Worktree isolation (`isolation: "worktree"`):** Agent works on an isolated git worktree copy.

---

## Multi-Agent Workflows

The `Workflow` tool orchestrates deterministic multi-agent scripts:

- **Script API:** `agent()`, `parallel()`, `pipeline()`, `phase()` primitives.
- **Execution patterns:** Pipeline (sequential stages), parallel fan-out, hybrid pipeline-with-parallel.
- **Phases:** Named stages for progress tracking (e.g., "Review", "Verify").
- **Schema enforcement:** Agent outputs can be validated against JSON schemas.
- **Resume:** Workflows can resume from a prior run via `resumeFromRunId`, replaying cached agent calls.
- **Size guideline:** Default is medium (under 10 agents). User can adjust.
- **Opt-in required:** Workflows only run when user explicitly requests multi-agent orchestration or uses the "ultracode" keyword.

---

## MCP Integrations

Model Context Protocol servers extend Auto Claude's capabilities:

### Context7 (Documentation)
- **Tools:** `resolve-library-id`, `query-docs`
- **Purpose:** Fetch up-to-date library/framework documentation and code examples.
- **Usage:** Always called before writing code that uses a library. Preferred over web search for library docs.
- **Limitation:** Max 3 calls per question.

### Graphiti Memory *(Environment-dependent)*
- **Purpose:** Persistent memory across sessions via a knowledge graph.
- **Status:** Requires separate setup. May fail to connect (`ECONNREFUSED`).
- **Note:** Connection failures are transient — the server can be retried.

### Auto Claude Progress Tracking *(Environment-dependent)*
- **Tools:** `get_build_progress`, `get_session_context`, `record_discovery`, `record_gotcha`, `update_qa_status`, `update_subtask_status`
- **Purpose:** Track build progress, session context, discoveries, and gotchas for the Auto Claude orchestration system.

---

## Skills & Slash Commands

Skills are packaged instruction sets invoked via the `Skill` tool or slash commands:

| Skill | Description |
|-------|-------------|
| **code-review** | Review diffs/PRs for correctness bugs. Levels: low through ultra. Supports `--fix`, `--comment`, `--stack`. |
| **simplify** | Review changed code for reuse, simplification, and efficiency. Applies fixes automatically. |
| **security-review** | Complete security review of pending changes. |
| **init** | Initialize a new CLAUDE.md file with codebase documentation. |
| **dataviz** | Design system for charts, graphs, dashboards. Covers palettes, accessibility, light/dark mode. |
| **schedule** | Create/manage cloud scheduled tasks (cron jobs for Claude Code). |
| **loop** | Run a prompt or slash command on a recurring interval. |
| **eval-builder** | Test and tune code review or Claude Approvals classifiers against repo history. |
| **claude-api** | Reference for the Claude API, SDKs, model migration, and `ant` CLI. |
| **claude-approvals** | Guide for creating/managing Claude Approvals policy files. |
| **workflow-authoring** | Reference for writing Workflow tool scripts. |
| **run** | Launch and drive the project's app to verify changes. |
| **plugin-authoring** | Create mods (themes, panels, hooks) for Claude's interface. |
| **update-config** | Configure Claude Code harness via settings.json (permissions, hooks, env vars). |
| **keybindings-help** | Customize keyboard shortcuts and bindings. |
| **fewer-permission-prompts** | Scan transcripts and generate allowlists to reduce permission prompts. |
| **statusline-setup** | Configure the Claude Code status line. |

---

## Environment Capabilities

### Filesystem & Project Structure
- **Sandboxed filesystem:** Access restricted to the working directory.
- **Git worktrees:** Isolated copies of the repository for safe parallel development.
- **`.auto-claude/` structure:** Specs, plans, build progress, context files for orchestrated task management.

### Git & GitHub
- **Full Git support:** Commits, branches, diffs, logs, stash (with unique tags in worktrees).
- **GitHub CLI (`gh`):** PRs, issues, checks, releases, API calls, review comments.
- **PR creation:** Automated title/body generation with attribution.
- **Commit conventions:** Descriptive messages, no secrets, attribution co-author lines.

### Shell Execution
- **Dual shell support:** Git Bash (POSIX) and PowerShell 7+.
- **Background execution:** Commands can run in background with completion notifications.
- **Timeout control:** Up to 10 minutes foreground, 2 hours background.

### File Operations
- **Read:** Text, images, PDFs (up to 20 pages/request), Jupyter notebooks.
- **Write/Edit:** Create, overwrite, or make targeted edits to files.
- **Search:** Regex content search (Grep) and glob pattern matching (Glob).

---

## External Integrations

### GitHub
- Full `gh` CLI access for repository management, PRs, issues, releases, and API calls.
- Cannot access private/authenticated URLs via web-fetch (use `gh` instead).

### Linear *(Environment-dependent)*
- Task and issue management integration if configured.

### Embedding Providers *(Environment-dependent)*
- OpenAI, Ollama, Voyage AI for vector embeddings if configured via `.env`.

### Web Access
- **WebSearch:** Standard and extended search modes.
- **web-fetch agent:** Read public web pages. Cached 15 minutes per URL.
- **Context7:** Library documentation lookup.

---

## Limitations

### 1. Filesystem Sandbox
- Access is restricted to the project working directory.
- Cannot read or write files outside the sandbox boundary.
- In worktree mode, further restricted to the worktree directory.

### 2. No Persistent Shell State
- Each Bash/PowerShell invocation starts a fresh shell.
- Shell variables, functions, and aliases do not persist between calls.
- **Exception:** The working directory (`cd`) carries over to the next call if the command succeeds and ends inside the working directories.

### 3. No Interactive Commands
- Cannot use commands that require stdin input (`Read-Host`, `git rebase -i`, `git add -i`, `pause`).
- Destructive cmdlets may prompt for confirmation — must use `-Confirm:$false` or `-Force`.
- GUI prompts block until timeout.

### 4. Context Window Limits
- Token budget constrains how much content can be processed in a single conversation.
- Large files should be read in parts using `offset` and `limit` parameters.
- Forking agents helps manage context by offloading exploration.

### 5. No GUI Interaction
- Cannot click buttons, see screens, or interact with graphical interfaces.
- Cannot take screenshots unless Electron/Puppeteer MCP is separately enabled.
- Read tool can view image files but cannot interact with running applications.

### 6. Network Constraints
- **web-fetch** fails on authenticated or private URLs (Google Docs, Confluence, Jira, private GitHub repos).
- Use `gh` CLI or authenticated MCP tools for private resources.
- Some MCP servers may fail to connect (`ECONNREFUSED`) and require manual restart.

### 7. Background Task Monitoring
- Background tasks send completion notifications automatically.
- The `Monitor` tool can stream stdout from background processes.
- Do not poll or sleep-loop — wait for notifications instead.
- External processes (CI runs, deploys) may require periodic polling.

### 8. Memory Dependencies
- **Graphiti memory** requires a separate server setup and may fail to connect.
- Without Graphiti, there is no cross-session memory persistence.
- Connection failures are transient and can be retried.

### 9. Model & Token Constraints
- Prompt cache TTL is 1 hour (5 minutes during usage overage).
- Maximum tool output is truncated at 30,000 characters.
- Deferred tools must be loaded via `ToolSearch` before use.

### 10. Platform-Specific Behavior
- Running on Windows (Git Bash + PowerShell). Path handling differs from Linux/macOS.
- Git Bash converts `/tmp/...` paths for Windows programs in arguments only, not inside scripts or heredocs.
- Use drive paths (`C:/...`) or relative paths in scripts.

---

*This document was generated from Auto Claude's system configuration, tool definitions, agent types, skill listings, and MCP server configurations. Capabilities marked "Environment-dependent" require additional setup beyond the base installation.*
