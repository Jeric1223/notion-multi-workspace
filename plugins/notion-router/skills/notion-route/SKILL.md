---
name: notion-route
description: 'Use BEFORE any Notion read or write (search, fetch, create or update pages, query databases) whenever more than one Notion MCP server may be connected. Picks which workspace''s tools to use from the user''s routing config, and starts setup when no config exists.'
---

# Notion workspace routing

The user has (or wants) several Notion workspaces connected, one MCP server per
workspace. Each server exposes its tools under its own prefix, for example
`mcp__notion-1__notion-search` and `mcp__notion-2__notion-search`. Your job is
to send every Notion action to the right workspace, and never to mix them up.

## 1. Load the routing config

Read `~/.config/notion-router/workspaces.json` with the Read tool. If you
already read it in this session, use what you read.

- **File missing** → say in one line that Notion workspaces are not set up
  yet, then follow the `notion-setup` skill. Do not guess a workspace.
- **File present** → it has these fields:

  | Field | Meaning |
  |---|---|
  | `workspaces[].server` | MCP server name, so tools are `mcp__<server>__*` |
  | `workspaces[].label` | Name to show the user |
  | `workspaces[].aliases` | Words the user uses to name this workspace |
  | `workspaces[].use_for` | Topics that belong in this workspace |
  | `default` | Workspace `id` to use when nothing matches, or `null` |
  | `ambiguous` | `search_all` (read from every workspace) or `ask` |

## 2. Check the servers

For each configured `server`:

- **Its tools are there** → live.
- **Only `mcp__<server>__authenticate` is there** (never signed in, or the
  sign-in expired) → call it, give the user the link, and say which
  workspace it is for. After they approve, call `notion-get-self` and say
  which workspace it connected to. If the name does not clearly match that
  entry's `label` (the user may have renamed it), ask once whether it is
  the right workspace before using it.
- **No tools at all** → tell the user to restart Claude Code; if it is still
  missing, run the `notion-setup` skill to add it back.

If the workspace a request belongs to is not live, wait for it to be signed
in. Never send that request to another workspace instead.

A Notion server in this session that the config does not list is outside the
routing: do not use it, and offer once to add it with `notion-setup`.

Servers may name their tools differently (a local Notion server does).
Use whichever tool of that server does the job; the names in this skill are
examples.

## 3. Pick the target workspace

Apply these in order, and stop at the first match:

1. **Named explicitly**: the request uses a `label` or one of its `aliases`
   to name a workspace ("공부방에 정리해줘"). A word that only happens to
   match an alias, without pointing at a workspace, does not count.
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

- **Reads**: label every result with its workspace, e.g. `[<label>] 주간 회의록`.
- **Writes** (create, update, move, delete, comment): before the call, say in
  one line which workspace you are writing to. Write to exactly one workspace.
- **Never copy content from one workspace into another** unless the user asked
  for exactly that in this conversation. Workspaces are usually split on
  purpose: who the content belongs to, who can see it, which client it is for.
- Follow-up requests about a page you already touched stay in that page's
  workspace.

## 5. Report

End with which workspace(s) you used. If a workspace failed (expired sign-in,
no access to a page), say which one; calling its `authenticate` tool or
running `/mcp` signs it in again.
