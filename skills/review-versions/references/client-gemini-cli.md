# Gemini CLI

Match the server URL in this guide for every connection, including installed connectors and plugins. If several connections match, use the one the owner chose or ask which to use before calling a tool. Skip setup if the connection works. Leave other settings and servers unchanged.

Prefer OAuth if the client supports it. For a manual token, follow [Manual access](manual-access.md). The owner saves the token in the client's private storage. Never ask for the token in chat or put it in source control.

Configuration: `~/.gemini/settings.json`

Merge this entry into your settings. Gemini CLI uses httpUrl for Streamable HTTP and expands ${VERSION_COMPARE_TOKEN} from its environment.

```
{
  "mcpServers": {
    "version-compare": {
      "headers": {
        "Authorization": "Bearer ${VERSION_COMPARE_TOKEN}"
      },
      "httpUrl": "https://version.compare/mcp",
      "oauth": {
        "enabled": false
      }
    }
  }
}
```

For this manual connection, start gemini with VERSION_COMPARE_TOKEN available. Open /mcp to check that version-compare is connected and list_sites is available. Send the connection-check request below and inspect the tool result. Do not use /mcp auth for a manual connection.

Gemini CLI MCP transport and headers: https://geminicli.com/docs/tools/mcp-server/

Gemini CLI settings and variable expansion: https://geminicli.com/docs/reference/configuration/

## Check the connection

With the owner's permission, send this request without including a token:

Find my Version Compare connection at the URL below. If I specified one, consider only that connection. If none matches, stop. If several still match, ask me which to use before calling a tool. Call only list_sites with {}. Report the sites or say the list is empty.
https://version.compare/mcp

A returned site list, including an empty list, confirms the connection. If access is refused, reconnect with OAuth or check that the client loaded its current manual token.
