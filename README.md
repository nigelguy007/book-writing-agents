# book-writing-agents

A portable set of Claude Code agents that take a non-fiction book from idea to a finished,
copy-edited manuscript — plus the orchestrator skill that runs them in order. No book content
included; this is the reusable machinery only.

This only works inside **Claude Code** (the CLI, claude.ai/code, or an IDE extension) — not in
a plain claude.ai chat. Custom agents and skills don't exist there.

## Setup

You need a free GitHub account and a Claude plan that includes Claude Code (Pro or higher).

**1. Make your own private copy.** On this page, click **Use this template** → **Create a new
repository**. Name it (e.g. `my-book`), choose **Private**, click **Create repository**. Your book
stays in your own private repo; nobody else can see it.

**2. Give Claude access to that copy.** Go to claude.ai/code, connect GitHub (or visit
claude.ai/connect-github), choose **Only select repositories**, and pick `my-book`. Then start a
new session and choose `my-book` as the repository.

**3. Describe your book in the chat** — no file editing needed:

> Please fill in book/book.config.md. My book is called "…". It's about … It's for … I want it
> to sound … My name is … About … chapters.

**4. Already written something?** Save drafts as plain text (`.txt`) or PDF. On GitHub, open
`book/source/` in your copy → **Add file** → **Upload files** → **Commit changes**. Then tell
Claude:

> My drafts are in book/source/. Please read all of them, set "Source material" to Yes in
> book.config.md, and write book/source/README.md listing which file (and which part of it)
> belongs to which chapter. Show me the map before you start writing.

Chapters are then built from your drafts, not from scratch. Anything left out goes on a per-chapter
cut list for your keep/cut decision; your original files are never changed.

**5. Write.** `/write-book blueprint` first, then `/write-book chapter 01`, `02`, … Use
`/write-book status` any time to see what's next.

## What's in here

- `.claude/agents/*.md` — eight subagents, each a markdown system prompt:
  book-strategist, book-researcher, chapter-writer, story-injector, developmental-editor,
  copy-editor, book-marketer, launch-strategist.
- `.claude/skills/write-book/` — the skill that orchestrates them.
- `scripts/` — status, build, memory-log, and to-do helper scripts; `agent_runner.py` to run
  any agent outside Claude Code via the Anthropic SDK.
- `book/book.config.md` — blank template; the only file that needs editing before first use.
- `book/book-bible.md`, `book/memory/` — blank running-memory scaffolding the agents read
  before writing and append to after.

## License

MIT — see [LICENSE](LICENSE). Copyright © 2026 Nigel Guy, [The Disruptive AI Enabler™](https://thedisruptiveaienabler.com).
