# Manual client setup

Use these options only when the desired client lacks a configured Nikiwa server. Preserve unrelated entries and respect the user's requested scope.

## Claude Code

Run `claude mcp add --transport http nikiwa https://pro-api.nikiwa.com/mcp/`, then choose Nikiwa under `/mcp` and authenticate. The Nikiwa Claude plugin already registers the server.

## Codex

Run `codex mcp add nikiwa --url https://pro-api.nikiwa.com/mcp/` followed by `codex mcp login nikiwa`.

## Antigravity

An installed native plugin supplies its own server. For manual setup, merge the Nikiwa entry below into the existing MCP configuration.

```json
{
  "mcpServers": {
    "nikiwa": {
      "serverUrl": "https://pro-api.nikiwa.com/mcp/"
    }
  }
}
```

## Other clients

Use the client's custom remote connector flow, selecting OAuth and the Nikiwa HTTPS endpoint. For Cursor, Windsurf, VS Code, Gemini CLI, OpenCode, OpenClaw and stdio bridges, consult the [Nikiwa installation guide](https://docs.nikiwa.com/mcp/install) for client-specific settings.

For a headless client with bearer authentication, store a Nikiwa API key in the client's secret store and reference it through its supported header mechanism. Avoid inline keys in shared configs, shell history or conversation. See [API key setup](https://docs.nikiwa.com/mcp/api-keys).
