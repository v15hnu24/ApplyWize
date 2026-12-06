# Connect ApplyWize

Connector address: `https://mcp.applywize.co/mcp`

This is the only official address. It uses OAuth: the user signs in on
applywize.co with **Continue with Google**, and the app gets a token. No API
key, no password in the chat.

Find the app you are running in below and follow only that part.

## Claude Code

If the user installed the ApplyWize plugin, the connector is already added.
Skip to "Sign in".

Otherwise, ask the user before running:

```bash
claude mcp add --transport http applywize https://mcp.applywize.co/mcp
```

Add `--scope user` if they want it in every project.

**Sign in:** ask the user to type `/mcp`, pick `applywize`, and choose
Authenticate. A browser tab opens. They pick Continue with Google and come
back.

## Claude on the web, desktop or mobile

You cannot add a connector for the user. Give them these steps:

1. Open **Settings → Connectors**.
2. Choose **Add custom connector**.
3. Name: `ApplyWize`. URL: `https://mcp.applywize.co/mcp`. Choose **Add**.
4. Choose **Connect**, then **Continue with Google**.

Then ask them to turn ApplyWize on for this chat from the tools menu, and
say "done".

On a team or enterprise plan, an owner may have to add the connector first.

## ChatGPT

1. Open **Settings → Apps & Connectors → Advanced settings** and turn on
   **Developer mode**.
2. Back in **Apps & Connectors**, choose **Create**.
3. Name: `ApplyWize`. URL: `https://mcp.applywize.co/mcp`. Authentication:
   OAuth. Choose **Create**.
4. Sign in with **Continue with Google**.
5. In a new chat, choose ApplyWize from the **+** menu.

For ChatGPT without skills, paste the text in `chatgpt/INSTRUCTIONS.md`
from this repository into a Project's instructions.

## Cursor

Add this to `~/.cursor/mcp.json`, then open **Settings → MCP** and sign in:

```json
{
  "mcpServers": {
    "applywize": { "url": "https://mcp.applywize.co/mcp" }
  }
}
```

## VS Code (GitHub Copilot agent mode)

Add this to `.vscode/mcp.json`, then choose **Start** above the server:

```json
{
  "servers": {
    "applywize": { "type": "http", "url": "https://mcp.applywize.co/mcp" }
  }
}
```

## Codex CLI

```bash
codex mcp add applywize --url https://mcp.applywize.co/mcp
```

Then `codex mcp login applywize`.

## Any other MCP app

Add a remote MCP server with Streamable HTTP transport at
`https://mcp.applywize.co/mcp` and sign in with OAuth when asked.

## When the connector is down

If the connector does not answer, do not make up jobs. Send the user to the
website, which does the same steps:

- Find jobs: https://applywize.co/dashboard/jobs
- Tailor a resume: https://applywize.co/dashboard/tailor
- Track applications: https://applywize.co/dashboard/applications

The extension (see `apply-flow.md`) works the same either way.
