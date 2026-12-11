# Claude Code

Match the server URL in this guide for every connection, including installed connectors and plugins. If several connections match, use the one the owner chose or ask which to use before calling a tool. Skip setup if the connection works. Leave other settings and servers unchanged.

Prefer OAuth if the client supports it. For a manual token, follow [Manual access](manual-access.md). The owner saves the token in the client's private storage. Never ask for the token in chat or put it in source control.

Configuration: `.mcp.json in your project root`

Merge the example into your project's .mcp.json. For OAuth, remove any existing Authorization header. If you already have a manual token, replace the "oauth" entry with "headers": {"Authorization": "Bearer ${VERSION_COMPARE_TOKEN}"}. Start Claude Code with VERSION_COMPARE_TOKEN set privately. Leave the placeholder in the file, not the token.

```
{
  "mcpServers": {
    "version-compare": {
      "oauth": {
        "clientId": "https://claude.ai/oauth/claude-code-client-metadata"
      },
      "type": "http",
      "url": "https://version.compare/mcp"
    }
  }
}
```

Approve the project server if prompted. Open /mcp and select version-compare. For OAuth, sign in and approve access in the window where you started if prompted. For a manual token, skip sign-in. Send the connection-check request below.

Email sign-in and consent: [OAuth](oauth.md)

Claude Code MCP configuration: https://code.claude.com/docs/en/mcp

## Check the connection

With the owner's permission, send this request without including a token:

Find my Version Compare connection at the URL below. If I specified one, consider only that connection. If none matches, stop. If several still match, ask me which to use before calling a tool. Call only list_sites with {}. Report the sites or say the list is empty.
https://version.compare/mcp

A returned site list, including an empty list, confirms the connection. If access is refused, reconnect with OAuth or check that the client loaded its current manual token.
