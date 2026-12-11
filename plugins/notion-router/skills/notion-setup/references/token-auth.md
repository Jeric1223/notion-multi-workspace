# Fallback: token authentication per workspace

Use this only when OAuth keeps connecting two servers to the same workspace.
A token belongs to exactly one workspace, so servers can never get mixed up.

Notion's MCP server accepts a token sent as a bearer token to
`https://mcp.notion.com/mcp`. Follow the token section of Notion's guide to
create one per workspace:
https://developers.notion.com/docs/get-started-with-mcp

## Steps (the user runs the secret parts)

1. The user creates a token for the workspace, following Notion's guide.
2. The user adds it to their shell profile themselves (`~/.zshrc` or `~/.bashrc`).
   Never ask them to paste it into the chat.

   ```bash
   export NOTION_TOKEN_WORK="..."
   ```

3. Replace the OAuth server with a header-based one. Single quotes keep
   `${NOTION_TOKEN_WORK}` unexpanded, so the config stores the variable name,
   not the token:

   ```bash
   claude mcp remove notion-work --scope user
   claude mcp add-json --scope user notion-work \
     '{"type":"http","url":"https://mcp.notion.com/mcp","headers":{"Authorization":"Bearer ${NOTION_TOKEN_WORK}"}}'
   ```

4. Restart Claude Code from a shell where the variable is set, then verify the
   server as in step 4 of the setup skill.

## Notes

- If the token approach still shows the wrong workspace, check that the token
  was created in the intended workspace and that the pages are shared with it
  where Notion requires that.
- To rotate a token, update the variable and restart Claude Code. The config
  does not change.
