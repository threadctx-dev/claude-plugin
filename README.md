# threadctx for Claude Code

**Claude Code that remembers, and knows what changed.**

```bash
npx threadctx setup
```

Open a new session. Claude's first reply starts with one line:

```text
threadctx · context B (81/100) · 2,140 tokens/session, 600 duplicated → /context-check · 3 memories in use
```

- **Memory between sessions.** Claude saves fixes, decisions and gotchas per repository (`memory_write`) and recalls only the relevant ones before similar work (`memory_query`). Unlike notes in CLAUDE.md, they cost no tokens until they are needed.
- **Checked before use.** Notes that name files or scripts that no longer exist, or contradict your instructions or lockfile, are flagged. Secrets and download-and-run instructions are refused and withheld. Old notes are flagged for review; expired and superseded ones are hidden.
- **Team memory in git.** Team notes live in `.threadctx/memory.json`, reviewed in pull requests. `npx threadctx memory check --team` fails CI when they drift.
- **Context checks.** `/memory-review`, `/context-check`, `/context-explain`, `/context-fix`: grade CLAUDE.md, AGENTS.md, Cursor, Copilot and Gemini instructions, and see the tokens they cost every session.

Runs locally through `npx threadctx@0.6.4`. No account, nothing uploaded.

Turn the opening line off: `sessionStart: { announce: false }` in `.threadctx/config.yaml`, or `THREADCTX_ANNOUNCE=0`.

Install by hand instead of `npx threadctx setup`:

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

How it works: https://threadctx.dev/guides/claude-code-memory · Privacy: https://threadctx.dev/privacy · Licence: Apache-2.0
