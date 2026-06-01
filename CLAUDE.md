# CLAUDE.md

@AGENTS.md

<!-- AGENTS.md (imported above) is the source of truth. Claude-only notes below take
     priority on any conflict. Keep shared/project rules in AGENTS.md, not here. -->

## Claude Code specifics

- The bot's runtime spawns Claude Code via the Agent SDK; the three hard rules in AGENTS.md
  (`.env`, `ANTHROPIC_API_KEY`, `TELEGRAPH_ENABLED`) all guard that integration — treat them as
  non-negotiable when editing `src/claude/`.
