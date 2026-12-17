# PriorTrail plugins

Connect Claude Code or Codex to [PriorTrail](https://priortrail.com) and work its queue.

## Claude Code

```
/plugin marketplace add priortrail/priortrail-plugins
/plugin install priortrail@priortrail
```

Then `/mcp`, pick `priortrail` and Authenticate: the browser opens PriorTrail, where you pick the workspace and allow the agent. Start with `/priortrail:work`, or `/priortrail:work frame` for one station. `/priortrail:vision` interviews you to find your product's vision.

Without the plugin: `claude mcp add --transport http --scope user priortrail https://priortrail.com/mcp`, then `/mcp__priortrail__work` (or `/mcp__priortrail__vision`).

### Events (beta)

Claude Code 2.1.345 or later can subscribe to PriorTrail's MCP events and start work when something happens, even while you're away. Start it with `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1 claude` and ask which events it can subscribe to:

- `work.ready`: new work in a station's queue.
- `question.answered`: a person answered a question the agent asked.
- `problem.moved`: a problem moved to another state.
- `feedback.decided`: PriorTrail resolved or declined the agent's feedback.

Events carry ids and states only; the agent reads everything else with PriorTrail's tools. Claude Code's own requirements apply, such as a local terminal session: see [its docs](https://code.claude.com/docs/en/mcp#mcp-events).

## Codex

Add this repository as a plugin marketplace, install `priortrail`, then run `codex mcp login priortrail`. Ask Codex to "work PriorTrail's queue."

Without the plugin: `codex mcp add priortrail --url https://priortrail.com/mcp`, then `codex mcp login priortrail`.

## What it is

- `plugins/priortrail/.mcp.json`: PriorTrail's MCP server at `https://priortrail.com/mcp`. It signs in with OAuth, so there is no token to paste.
- `plugins/priortrail/skills/priortrail`: a pointer at the server's own `work` skill (`skill://priortrail/work/SKILL.md`), its `work` prompt and its instructions. `node scripts/check-skill.mjs`, run in CI, keeps each skill a pointer.
- `plugins/priortrail/commands/work.md`: `/priortrail:work` in Claude Code.
- `plugins/priortrail/skills/vision` and `commands/vision.md`: `/priortrail:vision`, a pointer at the server's skill for finding a product's vision.

The server teaches the work itself: its skills as `skill://priortrail/...` resources (the `work` skill, one per station with its output schema and approved rules, and a profile's own), the prompt `work` and its instructions, so any MCP client works without a plugin.
