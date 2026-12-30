# Contributing to Awesome Coding Agent Hooks

Thanks for helping keep this list practical, accurate, and safe!

## Criteria

1. **Real Lifecycle Hooks**: The project must implement, wrap, or document deterministic coding-agent lifecycle hooks (e.g., `PreToolUse`, `BeforeTool`, `beforeShellExecution`, `PostToolUse`, `AfterTool`, `Stop`, `SubagentStop`, `Notification`, `SessionStart`) for at least one AI coding harness (Claude Code, Google Antigravity, Gemini CLI, Codex, Cursor, etc.).
2. **Inspectable & Honest**: Publicly reachable, non-archived repository with clear docs. No hidden telemetry, credential harvesting, malware, or quota/account-bypass tools.
3. **One Line, Objective Copy**: Describe *what the hook does*, not marketing superlatives ("the best", "revolutionary", "ultimate").

## Entry Format

```markdown
- [owner/repo](https://github.com/owner/repo) — Concise 1–2 sentence objective description stating what lifecycle events it hooks and which agent harnesses it supports.
```

## Multi-Category Entries

A single project may appear in more than one category **only** when it ships distinct, independently documented hook capabilities for each category (for example, a `PreToolUse` safety guard *and* a separate `Stop` anti-stall hook). Write a category-specific description for each entry instead of copy-pasting the same line.

## Submitting

1. Fork this repository and add your entry to the bottom of the matching section (or open the **Submit a Hook** issue form).
2. Double-check the URL opens cleanly (`200 OK`) and matches the exact repository name.
3. Open a pull request explaining briefly which hook event(s) and runtime(s) the project targets.
