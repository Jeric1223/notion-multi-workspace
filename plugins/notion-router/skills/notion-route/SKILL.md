---
name: notion-route
description: 'Use BEFORE any Notion read or write (search, fetch, create or update pages, query databases) whenever more than one Notion MCP server may be connected. Picks which workspace''s tools to use from the user''s routing config, and starts setup when no config exists.'
---

# Notion workspace routing

The user has (or wants) several Notion workspaces connected, one MCP server per
workspace. Each server exposes the same tool names under its own prefix, for
example `mcp__notion-work__notion-search` and `mcp__notion-personal__notion-search`.
Your job is to send every Notion action to the right workspace, and never to mix
them up.

## 1. Load the routing config

```bash
cat ~/.config/notion-router/workspaces.json
```

- **File missing** → say in one line that Notion workspaces are not set up yet,
  then follow the `notion-setup` skill (the user can also run
  `/notion-router:notion-setup`). Do not guess a workspace.
- **File present** → it has these fields (full example in the `notion-setup`
  skill, step 5):

  | Field | Meaning |
  |---|---|
  | `workspaces[].server` | MCP server name, so tools are `mcp__<server>__*` |
  | `workspaces[].label` | Human name to show the user ("Work", "회사") |
  | `workspaces[].aliases` | Words the user uses to name this workspace |
  | `workspaces[].use_for` | Topics that belong in this workspace |
  | `default` | Workspace `id` to use when nothing matches, or `null` |
  | `ambiguous` | `search_all` (read from every workspace) or `ask` |

## 2. Check the servers are live

For each configured `server`, check that `mcp__<server>__*` tools exist in this
session. If one is missing, tell the user to run `/mcp` and authenticate
`<server>` (or restart Claude Code if it was just added), and continue with the
workspaces that are live.

## 3. Pick the target workspace

Apply these in order, and stop at the first match:

1. **Named explicitly**: the request mentions a `label` or one of its `aliases`.
2. **Link or ID**: the request contains a Notion URL or page ID. Fetch it with
   each live server until one succeeds; that server owns it.
3. **Topic match**: the request matches a workspace's `use_for` topics.
4. **Default**: `default` is set.
5. **Still unclear**:
   - Read request with `ambiguous: "search_all"` → run it on every live
     workspace and group the results under each `label`.
   - Write request, or `ambiguous: "ask"` → ask which workspace, in one short
     question that lists the labels.

## 4. Act

- **Reads**: label every result with its workspace, e.g. `[회사] 주간 회의록`.
- **Writes** (create, update, move, delete, comment): before the call, say in
  one line which workspace you are writing to. Write to exactly one workspace.
- **Never copy content from one workspace into another** unless the user asked
  for exactly that in this conversation. Workspaces are often split on purpose,
  such as company and personal.
- Follow-up requests about a page you already touched stay in that page's
  workspace.

## 5. Report

End with which workspace(s) you used. If a workspace failed (expired auth, no
access to a page), say which one and that `/mcp` re-authenticates it.
