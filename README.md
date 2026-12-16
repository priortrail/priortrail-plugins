# PriorTrail plugins

Connect Claude Code or Codex to [PriorTrail](https://priortrail.com) and work its queue.

## Claude Code

```
/plugin marketplace add priortrail/priortrail-plugins
/plugin install priortrail@priortrail
```

Then `/mcp`, pick `priortrail` and Authenticate: the browser opens PriorTrail, where you pick the workspace and allow the agent. Start with `/priortrail:work`, or `/priortrail:work frame` for one station.

Without the plugin: `claude mcp add --transport http --scope user priortrail https://priortrail.com/mcp`, then `/mcp__priortrail__work`.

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
- `plugins/priortrail/skills/priortrail`: how to work the queue (lease, read, do, submit, release, ask a person).
- `plugins/priortrail/commands/work.md`: `/priortrail:work` in Claude Code.

The server itself teaches the work too: it offers the prompt `work` and says how in its instructions, so any MCP client works without a plugin.
