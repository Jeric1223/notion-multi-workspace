---
name: notion-setup
description: 'Set up or change multiple Notion workspace connections in Claude Code: add one Notion MCP server per workspace, verify each one, and write the routing config. Use when the user runs /notion-router:notion-setup, asks to add, remove or rename a Notion workspace, or when notion-route finds no config.'
---

# Notion multi-workspace setup

Goal: one Notion MCP server per workspace, each authenticated to a different
workspace, plus `~/.config/notion-router/workspaces.json` that maps them.
Run every shell command yourself. Ask the user only for what you cannot know.

## 0. Look at what already exists

```bash
claude mcp list
cat ~/.config/notion-router/workspaces.json 2>/dev/null
```

- An existing server pointing at `https://mcp.notion.com/mcp` (often named
  `notion`) is already connected to one workspace. Offer to keep it as one of
  the workspaces instead of adding a duplicate.
- An existing config means this is a change (add, remove, rename), not a first
  setup. Skip to the matching step.

## 1. Ask about the workspaces (one round)

Ask, with AskUserQuestion if available:

- How many workspaces, and a short label for each ("회사", "개인").
- What each one is for (a few topics: meeting notes, study notes, side projects).
- Which one to use when a request matches none (or none).

Derive a slug from each label for the server name: `notion-<slug>`, lowercase
ASCII and hyphens (회사 → `notion-work`, 개인 → `notion-personal`). Tell the
user the names you picked.

## 2. Add one server per workspace

```bash
claude mcp add --transport http --scope user notion-<slug> https://mcp.notion.com/mcp
```

If a name is taken, pick another slug rather than overwriting.

## 3. Have the user authenticate each one

New servers load at session start, so tell the user, in this order:

1. Restart Claude Code (`/exit`, then `claude`, then `/notion-router:notion-setup`
   again; setup picks up from step 4 because the servers exist).
2. Run `/mcp`, choose `notion-<slug>`, Authenticate.
3. On Notion's consent screen, **pick the matching workspace** in the workspace
   selector before approving. This is the step that decides which workspace the
   server talks to.
4. Repeat for the next server.

## 4. Verify every mapping

For each server, call a cheap identifying tool (`mcp__notion-<slug>__notion-get-self`
if present, otherwise `notion-search` with a short query) and show the user the
workspace or account it returned. Ask them to confirm each one is the workspace
they meant.

**If two servers return the same workspace**, the OAuth session was reused.
Have the user remove and re-add that server, and authenticate it again in a
browser where they switch workspaces first. If it still sticks, switch that
workspace to token authentication: follow `references/token-auth.md`.

## 5. Write the config

```bash
mkdir -p ~/.config/notion-router
```

Write `~/.config/notion-router/workspaces.json` in this shape, one entry per
workspace:

```json
{
  "version": 1,
  "default": "work",
  "ambiguous": "search_all",
  "workspaces": [
    {
      "id": "work",
      "server": "notion-work",
      "label": "회사",
      "aliases": ["회사", "업무", "work"],
      "use_for": ["회의록", "업무 일지", "프로젝트 문서"]
    }
  ]
}
```

Show the final file to the user.

## Changes after setup

- **Add**: steps 1 to 5 for the new workspace only, then append it to the config.
- **Remove**: `claude mcp remove notion-<slug> --scope user`, then delete its
  entry from the config. Confirm with the user first.
- **Rename or retopic**: edit `label`, `aliases`, `use_for` in the config. The
  server name can stay.

## Rules

- Never ask the user to paste a token or password into the chat. Tokens go into
  their own shell profile or password manager (see `references/token-auth.md`).
- Never delete a server or config entry the user did not ask to remove.
- This setup works in Claude Code. In claude.ai on the web, a second Notion
  connector cannot be added; say so if the user asks about the web.
