---
name: notion-setup
description: 'Set up, extend or change Notion workspace connections in Claude Code: add one Notion MCP server per workspace, sign each one in, and write the routing config automatically. Use when the user runs /notion-router:notion-setup, asks to connect a Notion workspace or another one, says "노션 연결 계속" after a restart, asks to remove or rename a workspace, or when notion-route finds no config or a configured server that is not signed in.'
---

# Notion multi-workspace setup

Goal: one Notion MCP server per workspace, each signed in to a different
workspace, and `~/.config/notion-router/workspaces.json` that maps them.
The user should only answer one question, restart once, and approve each
workspace in the browser. Run every command yourself, and take everything
else from what the servers return.

## 0. Look at what exists

```bash
claude mcp list
```

Read `~/.config/notion-router/workspaces.json` with the Read tool (it may not
exist yet).

- **User-added servers** pointing at `https://mcp.notion.com/mcp`, whatever
  their name, and any server the config lists (it may be a local token
  server), are workspaces already, signed in or not. Keep them.
- **A `claude.ai Notion` connector**: Claude Code hides it as a duplicate as
  soon as a user-added server uses the same URL. Say in one line that its
  workspace gets its own server too, and that claude.ai on the web is not
  affected. Never put `claude_ai_Notion` in the config.
- **A config entry whose server is missing** from the list: offer to add it
  back before anything else, under the same `server` name the config uses
  (the `notion-<n>` rule in step 2 is only for new workspaces).
- **Servers exist but some are not signed in or not in the config**: go to
  step 4. This is how setup resumes after the restart.

## 1. Ask one question

"How many Notion workspaces do you use in total?" Use AskUserQuestion if
available and show the workspaces already connected. The difference is how
many servers to add. Do not ask for names, purposes or a default: step 6
takes them from the workspaces themselves.

## 2. Add every missing server at once

```bash
claude mcp add --transport http --scope user notion-<n> https://mcp.notion.com/mcp
```

`<n>` is the next unused number (`notion-1`, `notion-2`, ...). Never
overwrite an existing server. The name is internal; the user sees the label.
It is a number because the workspace name is only known after sign-in, and
renaming a server later means signing in again.

## 3. Restart once

New servers load only when a session starts. Add all of them first, then
tell the user, in one short block:

1. `/exit`, then start `claude` again.
2. Say "노션 연결 계속" (or run `/notion-router:notion-setup`).

Stop here until they come back.

## 4. Sign in each server

Only servers that expose `mcp__<server>__authenticate` (and
`complete_authentication`) need this. A server with its real tools is
already signed in: skip it. One server at a time:

1. Call `authenticate` and give the user the link.
2. Tell them: on Notion's consent screen, choose the workspace this
   connection is for in the workspace selector, then approve. If that
   workspace belongs to another Notion account (for example a work email),
   sign in to that account in the browser first: the selector lists only
   the signed-in account's workspaces. Name the workspaces already connected
   so they don't pick one twice.
3. When they say it's done, go on. If the browser could not open the
   callback page, ask for the full `http://localhost:.../callback?...` URL
   from the address bar and pass it to `complete_authentication`.

If a server has neither its real tools nor `authenticate`, have them run
`/mcp` and pick that server to authenticate.

## 5. Verify

Call `notion-get-self` on every server. It returns the workspace id and
name, and the user. A server without `notion-get-self` (a local token
server) is checked as `references/token-auth.md` describes, and keeps the
label it has in the config.

If two servers return the same workspace id, the browser reused the earlier
sign-in. Do not save the duplicate. Redo the server added in this run, never
one already in the config; if both are new, ask which workspace each was
meant for. Have the user switch to the right workspace or account in the
browser, then remove that server (`claude mcp remove <server> --scope user`),
add it again, restart and sign in. If it keeps happening, follow
`references/token-auth.md`.

## 6. Build the entries

For each new server, without asking:

| Field | Value |
|---|---|
| `id` | the workspace name as lowercase ASCII and hyphens; the server name if nothing is left |
| `server` | the server name |
| `label` | the workspace name from `notion-get-self` |
| `aliases` | the label plus short forms people would say (drop "'s Notion", "workspace") |
| `use_for` | up to 5 topics, below |

For `use_for`, search the pages the user created:
`notion-search` with `{"query": "", "filters": {"created_by_user_ids": ["me"]}, "page_size": 20}`.
Name the themes those titles share ("Redis 정리", "Kafka 실습" → "백엔드 공부"),
not the titles themselves. Leave it empty if nothing comes back.

Entries that already exist keep their values; only new ones are added. A new
config starts with `"default": null` and `"ambiguous": "search_all"`.

## 7. Save and summarize

Create `~/.config/notion-router` if needed and write the config:

```json
{
  "version": 1,
  "default": null,
  "ambiguous": "search_all",
  "workspaces": [
    {
      "id": "study-room",
      "server": "notion-1",
      "label": "공부방",
      "aliases": ["공부방"],
      "use_for": ["백엔드 공부", "독서 노트", "알고리즘"]
    }
  ]
}
```

Show one table (label, server, topics) and end with: "부르는 이름이나 주제를
바꾸고 싶으면 말씀만 하세요." Nothing else is needed from the user.

## Changes later

- **Add**: steps 1 to 7 for the new servers only (one restart).
- **Remove**: confirm with the user, then `claude mcp remove <server> --scope user`
  and delete its entry. If it was the `default`, set `default` to `null`.
- **Rename or retopic**: edit `label`, `aliases`, `use_for`. The server name
  stays.
- **Default or ambiguous behavior**: edit `default` (an `id` or `null`) and
  `ambiguous` (`search_all` or `ask`).

## Rules

- Never ask for a token or password in the chat. Tokens go in the user's
  shell profile or password manager (`references/token-auth.md`).
- Never remove or overwrite a server or config entry the user did not ask
  to change.
- This works in Claude Code only. In claude.ai on the web a second Notion
  connector cannot be added; say so if asked.
