# Awesome Coding Agent Hooks [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of deterministic **lifecycle hooks** (`PreToolUse`, `BeforeTool`, `beforeShellExecution`, `PostToolUse`, `Stop`, `Notification`, `SessionStart`) for AI coding agents — **Claude Code, Google Antigravity, Gemini CLI, Codex, and Cursor**.

Prompts can be forgotten or talked around. Lifecycle hooks run *outside* the model loop and deterministically block dangerous commands, catch leaked secrets, prevent silent stalls, verify edits, and notify you when input is needed.

---

## Contents

- [Lifecycle Event Crosswalk](#lifecycle-event-crosswalk)
- [Safety & Destructive-Command Guards](#safety--destructive-command-guards)
- [Anti-Stall, Loop Control & Verification Gates](#anti-stall-loop-control--verification-gates)
- [Secret Hygiene, Audit Trails & Checkpoints](#secret-hygiene-audit-trails--checkpoints)
- [Observability, Telemetry & Live Monitoring](#observability-telemetry--live-monitoring)
- [Notifications & Audio Alerts](#notifications--audio-alerts)
- [SDKs, Frameworks & Reference Guides](#sdks-frameworks--reference-guides)
- [Official Documentation](#official-documentation)
- [Related Lists](#related-lists)
- [Contributing](#contributing)

---

## Lifecycle Event Crosswalk

Exact event names differ by runtime, though the patterns are portable:

| Lifecycle Moment | Claude Code | Google Antigravity | Gemini CLI | Cursor |
| :--- | :--- | :--- | :--- | :--- |
| Before a shell / tool call | `PreToolUse` | `PreToolUse` | `BeforeTool` | `beforeShellExecution` |
| After a file edit / tool call | `PostToolUse` | `PostToolUse` | `AfterTool` | `afterFileEdit` |
| Turn / loop completion check | `Stop` / `SubagentStop` | `Stop` | `AfterAgent` | `stop` |
| User input / alert | `Notification` | — | `Notification` | — |

---

## Safety & Destructive-Command Guards

Hooks that intercept shell, Git, filesystem, cloud, or database commands *before* execution.

- [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard) — Fast Rust safety hook blocking destructive shell, Git, database, Kubernetes, Docker, cloud, and Terraform commands with heredoc/inline-script scanning (`50+` packs). Works with Claude Code, Codex, Gemini, Copilot, Cursor, and more.
- [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) — Blocks destructive Git/filesystem commands and sensitive-file access across Claude Code, Antigravity CLI, Codex, Cursor, Gemini CLI, Copilot CLI, VS Code, and other harnesses.
- [karanb192/claude-code-hooks](https://github.com/karanb192/claude-code-hooks) — Claude Code guard hooks and installable plugin marketplace covering safety, cost, observability, and productivity.
- [asabadyr/gemini-mpm](https://github.com/asabadyr/gemini-mpm) — Native `PreToolUse` AST inline-Python and quote-aware shell Deletion Shield for Google Antigravity blocking `rm`, `git clean`, `git reset --hard`, `git push --force`, and unsafe heredoc writes (with strict allowlists for safe scratch cleanups).
- [yurukusa/cc-safe-setup](https://github.com/yurukusa/cc-safe-setup) — Maintained safety hook suite (`914` tested examples, one-command install) blocking destructive operations at the tool boundary, plus Git, credential, and token-spike guards for Claude Code.
- [yurukusa/claude-code-hooks](https://github.com/yurukusa/claude-code-hooks) — Original `16` Claude Code safety hooks (kept for backward compatibility; succeeded by `cc-safe-setup`).
- [inoX-Network/claude-code-safety-guard](https://github.com/inoX-Network/claude-code-safety-guard) — Deterministic `PreToolUse` command guard with a 3-level override system and self-protection against destructive operations in Claude Code.
- [elertan/claude-code-rm-guard](https://github.com/elertan/claude-code-rm-guard) — Pure-Python `PreToolUse` hook parsing shell wrappers (`sudo`, `bash -c`) with `shlex` to block deletions outside the current working directory.
- [alexknowshtml/claude-code-safety-hooks](https://github.com/alexknowshtml/claude-code-safety-hooks) — Layered safety primitives for Claude Code combining a dangerous-command guard with untrusted-content defense.
- [safelatch-dev/safelatch](https://github.com/safelatch-dev/safelatch) — Offline security audit, shell-aware rewind, and `PreToolUse` runtime guard for Antigravity, Claude Code, and Cursor.
- [0xheycat/prodseal](https://github.com/0xheycat/prodseal) — Checks Antigravity projects for production risks and pairs checks with a hardening workflow.

---

## Anti-Stall, Loop Control & Verification Gates

`Stop` / `PostToolUse` hooks that prevent silent coordinator stalls, enforce review/test completion, and validate edits immediately after writes.

- [asabadyr/gemini-mpm](https://github.com/asabadyr/gemini-mpm) — Deterministic `Stop` hook (`swarm-stop-guard.py`) for Google Antigravity preventing silent coordinator stalls and enforcing closed-loop `Visible Self-Check` dispositions (`3/3` circuit breaker) at zero token cost on clean turns.
- [Pamacea/parry](https://github.com/Pamacea/parry) — Real-time CLI proxy/linter for validating AI-generated code during Claude Code runs.
- [ambernova/AgentMeshMessenger](https://github.com/ambernova/AgentMeshMessenger) — Local-first cross-agent message bus (Antigravity, Claude Code, Codex, Cursor, MCP) with lifecycle hooks, governance gates, unified inbox, and workflow analytics.
- [agy-plugins/APT](https://github.com/agy-plugins/APT) — Parallel development workspace for Antigravity 2.0 using hooks, isolated Git worktree threads, and pending-decision gates.

---

## Secret Hygiene, Audit Trails & Checkpoints

Hooks and companion CLI guards that scan staged diffs for secrets, snapshot dirty working trees, and record review/provenance trails.

- [git-ai-project/git-ai](https://github.com/git-ai-project/git-ai) — Git extension and hook integrations (`AfterTool` / post-edit checkpoints) tracking AI-generated code provenance inside normal Git history.
- [txampa/claude-code-security-kit](https://github.com/txampa/claude-code-security-kit) — Security hook toolkit scanning shell commands and diffs for secrets and risky operations in Claude Code.
- [asabadyr/gemini-mpm](https://github.com/asabadyr/gemini-mpm) — Zero-dependency `mpm-git-guard.py` (`snapshot`, `audit`, `restore`, `secret-scan`), per-project opt-in reviewer-only `Reviewed-By-Model` Git trailers, and an always-on local `.agents/audit/review-log.jsonl` audit log for Google Antigravity.

---

## Observability, Telemetry & Live Monitoring

Hooks and lightweight sidecars that expose live agent state, token burn, and hang detection.

- [rimenine/antigravity-status-monitor](https://github.com/rimenine/antigravity-status-monitor) — Real-time Antigravity sidecar tracking agent phases, lifecycle hooks, upstream reachability, and session token stats to separate active work from silent hangs.
- [ostrakon-app/antigravity-plugin](https://github.com/ostrakon-app/antigravity-plugin) — Antigravity telemetry plugin streaming lifecycle hook events (sessions, turns, tools, subagents, skills, token counts) to a self-hosted Ostrakon server.
- [asabadyr/gemini-mpm](https://github.com/asabadyr/gemini-mpm) — Pairs a zero-token continuous OS watchdog (`mpm-live-watch.py`, exit codes `10..20` for loops/stalls/orphaned tasks) with the bundled read-only `agy-mpm-landscape` sidebar panel displaying live subagent trees and self-calibrating range ETAs.

---

## Notifications & Audio Alerts

Stop babysitting terminals — get audio or desktop alerts when an agent finishes or waits on approval.

- [PeonPing/peon-ping](https://github.com/PeonPing/peon-ping) — Voice/sound notifications (Warcraft III Peon and more) for Claude Code, Codex, IDEs, and other AI coding agents.
- [shanraisshan/claude-code-hooks](https://github.com/shanraisshan/claude-code-hooks) — Voice notification triggers wired across Claude Code lifecycle hooks.

---

## SDKs, Frameworks & Reference Guides

Toolkits and masterclasses for authoring clean, testable, cross-harness hooks.

- [disler/claude-code-hooks-mastery](https://github.com/disler/claude-code-hooks-mastery) — Comprehensive reference and working examples spanning Claude Code hook lifecycle events, payloads, and orchestration patterns.
- [GowayLee/cchooks](https://github.com/GowayLee/cchooks) — Lightweight Python SDK abstracting stdin/stdout JSON parsing and response contracts for Claude Code hooks.

---

## Official Documentation

- [Claude Code Hooks Reference](https://docs.anthropic.com/en/docs/claude-code/hooks) — Official `PreToolUse`, `PostToolUse`, `Stop`, `SubagentStop`, `Notification`, and `SessionStart` docs.
- [Google Antigravity Hooks Docs](https://antigravity.google/docs/hooks) — Official Antigravity lifecycle hook configuration and payload reference.
- [Gemini CLI Hooks Docs](https://geminicli.com/docs/hooks/) — Official `BeforeTool`, `AfterTool`, `AfterAgent`, and JSON I/O contract docs.
- [Cursor Agent Hooks Docs](https://cursor.com/docs/agent/hooks) — Official `hooks.json` schema (`beforeShellExecution`, `afterFileEdit`, `failClosed`, etc.).

---

## Related Lists

- [biTQ-m/awesome-antigravity-plugins](https://github.com/biTQ-m/awesome-antigravity-plugins) — Curated index of Google Antigravity plugins, UI sidecars, hooks, MCP bundles, and skills.
- [MichaelZelbel/awesome-antigravity](https://github.com/MichaelZelbel/awesome-antigravity) — Curated Antigravity IDE extensions, safety tools, and multi-agent workflows.
- [rohitg00/awesome-claude-code-toolkit](https://github.com/rohitg00/awesome-claude-code-toolkit) — Large directory of Claude Code plugins, agents, skills, commands, and hooks.
- [ithiria894/awesome-claude-code-hooks](https://github.com/ithiria894/awesome-claude-code-hooks) — Curated collection of event-driven Claude Code hooks.
- [loqimean/awesome-claude-code-hooks](https://github.com/loqimean/awesome-claude-code-hooks) — Curated list of Claude Code hooks, guides, and tools.
- [kodustech/awesome-ai-code-review](https://github.com/kodustech/awesome-ai-code-review) — Curated AI PR review agents, linters, and papers.

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request, or use the [Submit Hook issue form](.github/ISSUE_TEMPLATE/submit-hook.yml).

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, contributors have waived all copyright and related or neighboring rights to this list.
