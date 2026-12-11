# Fallback: token authentication per workspace

Use this only when OAuth keeps connecting two servers to the same workspace.
A token belongs to exactly one workspace, so servers can never get mixed up.

**Check the plan first.** Notion's hosted MCP server accepts an MCP token,
but only on **Business and Enterprise** plans, and only a **workspace owner**
can create one (Notion: get-started-with-mcp, FAQ). On other plans, or if the
user is not the owner, go to "Option B" below.

Throughout, `notion-<n>` is the server being switched and
`NOTION_TOKEN_<N>` the variable that holds its token (for example
`notion-2` and `NOTION_TOKEN_2`).

## Rules

- The user creates and stores the token. Never ask them to paste it into
  the chat.
- The token goes in their shell profile (`~/.zshrc` or `~/.bashrc`) or a
  password manager, never in a file in this repo:

  ```bash
  export NOTION_TOKEN_2="..."
  ```

- Single quotes in the commands below keep `${NOTION_TOKEN_2}` unexpanded,
  so the Claude Code config stores the variable name, not the token.

## Option A: MCP token on the hosted server (Business / Enterprise)

1. A workspace owner creates a token with **New MCP token** in the Notion
   Developer portal: https://developers.notion.com/docs/get-started-with-mcp
2. The user exports it as above.
3. Replace the OAuth server with a header-based one:

   ```bash
   claude mcp remove notion-2 --scope user
   claude mcp add-json --scope user notion-2 \
     '{"type":"http","url":"https://mcp.notion.com/mcp","headers":{"Authorization":"Bearer ${NOTION_TOKEN_2}"}}'
   ```

4. Restart Claude Code from a shell where the variable is set, then verify
   with step 5 of the setup skill.

## Option B: local server with an integration token (any plan)

Notion's open-source server `@notionhq/notion-mcp-server` runs on the user's
machine. Its README says it is **no longer actively maintained** and offers
keyword search only, so use it only when Option A is not possible.

1. The user creates an **internal** integration at
   https://www.notion.so/profile/integrations in the right workspace. For
   read-only use, give it only "Read content".
2. The user connects the pages it should see: the integration's **Access**
   tab, or "Connect to integration" in a page's ••• menu. Pages not
   connected stay invisible to it.
3. The user exports the token (`ntn_...`) as above.
4. Replace the server:

   ```bash
   claude mcp remove notion-2 --scope user
   claude mcp add-json --scope user notion-2 \
     '{"type":"stdio","command":"npx","args":["-y","@notionhq/notion-mcp-server"],"env":{"NOTION_TOKEN":"${NOTION_TOKEN_2}"}}'
   ```

5. Restart Claude Code from a shell where the variable is set. This server
   has no `notion-get-self`, and its tool names differ from the hosted
   server's: verify by searching for a page the user knows is in that
   workspace.

## Notes

- If the wrong workspace still shows up, check that the token was created
  in the intended workspace and, for Option B, that the pages are connected
  to the integration.
- To rotate a token, update the variable and restart Claude Code. The
  config does not change.
