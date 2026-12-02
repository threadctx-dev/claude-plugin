# threadctx for Claude Code

**Claude Code that remembers, and knows what changed.**

Privacy policy: https://threadctx.dev/privacy

Claude Code starts every session from zero, and notes kept in CLAUDE.md are loaded in full every session and go stale
when files move. threadctx gives each repository a memory that Claude recalls only when relevant, and checks every
entry against the code before Claude reads it.

- **Checked memory.** Before non-trivial work Claude runs `npx threadctx memory query`; after a non-obvious fix it runs
  `npx threadctx memory add`. Entries that name files or scripts that no longer exist, or contradict your instructions
  or lockfile, are flagged. Secrets and download-and-run instructions are refused.
- **Context checks.** `/threadctx:context-check` grades CLAUDE.md, AGENTS.md, Cursor, Copilot and Gemini instructions
  and MCP configs: dead paths, conflicts, duplication, hidden characters, secrets, and the tokens they cost every session.
- **Memory review.** `/threadctx:memory-review` shows what Claude remembers and fixes what went stale, with you.
- **Hosted checks.** The plugin's MCP server, `https://threadctx.dev/check/mcp`, is read-only and needs no sign-in.

**What runs where.** Memory, `/threadctx:context-check` and `/threadctx:memory-review` run on your machine through
`npx threadctx` (Node 20+; the package is downloaded from npm), and Claude asks before each command. Personal memory
stays in `~/.threadctx/local.json`; team memory is `.threadctx/memory.json` in your repository, reviewed in pull
requests. The hosted check tools are different: they send the instruction-file text Claude passes them, or the name
of a public GitHub repository, to threadctx.dev. That text is analysed for the request and not stored or logged;
public repository results are cached for an hour.

How it works: https://threadctx.dev/guides/claude-code-memory ·
Support: hello@threadctx.dev · Licence: Apache-2.0
