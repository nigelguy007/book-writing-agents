# book-writing-agents

A portable set of Claude Code agents that take a non-fiction book from idea to a finished,
copy-edited manuscript — plus the orchestrator skill that runs them in order. No book content
included; this is the reusable machinery only.

This only works inside **Claude Code** (the CLI, claude.ai/code, or an IDE extension) — not in
a plain claude.ai chat. Custom agents and skills don't exist there.

## Setup

1. Get Claude Code running on your own Anthropic account — claude.ai/code, or
   `npm install -g @anthropic-ai/claude-code` and sign in.
2. Clone this repo (or start a new Claude Code project from it directly):
   ```
   git clone https://github.com/nigelguy007/book-writing-agents
   ```
3. Open `book/book.config.md` and fill in every `[bracketed]` field — title, topic, reader,
   tone, author, etc. The pipeline refuses to draft chapters while placeholders remain.
4. If you have existing raw drafts/notes for the book, put them in `book/source/` and set
   "Source material: Yes" in the config, so chapters get *consolidated* from that material
   instead of written from nothing.
5. In Claude Code, run `/write-book` and follow its prompts — it dispatches to the right
   agent for each stage (strategy → outline → research → draft/consolidate → story pass →
   developmental edit → copy edit → marketing → launch).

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
