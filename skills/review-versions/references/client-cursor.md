# Cursor

Match the server URL in this guide for every connection, including installed connectors and plugins. If several connections match, use the one the owner chose or ask which to use before calling a tool. Skip setup if the connection works. Leave other settings and servers unchanged.

Prefer OAuth if the client supports it. For a manual token, follow [Manual access](manual-access.md). The owner saves the token in the client's private storage. Never ask for the token in chat or put it in source control.

Configuration: `~/.cursor/mcp.json`

Merge this entry into your global configuration, or .cursor/mcp.json at the project root. Cursor connects directly using url and headers; it expands ${env:VERSION_COMPARE_TOKEN} in the header. Fully quit and relaunch Cursor with that environment variable available. Remote servers cannot use envFile. Do not add an OAuth auth object.

```
{
  "mcpServers": {
    "version-compare": {
      "headers": {
        "Authorization": "Bearer ${env:VERSION_COMPARE_TOKEN}"
      },
      "url": "https://version.compare/mcp"
    }
  }
}
```

Open Customize in the sidebar and enable version-compare. In Agent chat, make its tools available. Send the connection-check request below, approve the read-only tool call if prompted, and inspect the tool result.

Cursor MCP locations, headers, and interpolation: https://cursor.com/docs/mcp#config-interpolation

## Check the connection

With the owner's permission, send this request without including a token:

Find my Version Compare connection at the URL below. If I specified one, consider only that connection. If none matches, stop. If several still match, ask me which to use before calling a tool. Call only list_sites with {}. Report the sites or say the list is empty.
https://version.compare/mcp

A returned site list, including an empty list, confirms the connection. If access is refused, reconnect with OAuth or check that the client loaded its current manual token.
