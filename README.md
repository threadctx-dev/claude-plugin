# threadctx for Claude Code

Checked memory and context checks for coding agents.

- **Checked memory.** Claude remembers fixes, decisions and gotchas per repository (`memory_query`, `memory_write`, `memory_review`). Every entry is checked against the code before Claude sees it: entries that name files or scripts that no longer exist, or contradict your instructions or lockfile, are flagged; secrets and unsafe instructions are refused and withheld. Team memory lives in `.threadctx/memory.json` and is reviewed in pull requests.
- **Session start.** Each session opens with your context grade, the tokens your instruction files cost every session and how many are duplicated, and memory health.
- **Context checks.** `/context-check`, `/context-explain`, `/context-fix` and `/memory-review`; grades AGENTS.md, CLAUDE.md, Cursor, Copilot and Gemini context.

Runs locally through `npx threadctx@0.6.0`. Nothing is uploaded.

Install:

```bash
claude plugin marketplace add threadctx-dev/claude-plugin
claude plugin install threadctx@threadctx
```

Or inside Claude Code:

```
/plugin marketplace add threadctx-dev/claude-plugin
/plugin install threadctx@threadctx
```

If you used `threadctx-mcp` before, remove that MCP server after installing: both use `~/.threadctx/local.json`, and your notes carry over.

Docs: https://threadctx.dev · Privacy: https://threadctx.dev/privacy · Licence: Apache-2.0
