# OpenCode

Match the server URL in this guide for every connection, including installed connectors and plugins. If several connections match, use the one the owner chose or ask which to use before calling a tool. Skip setup if the connection works. Leave other settings and servers unchanged.

Prefer OAuth if the client supports it. For a manual token, follow [Manual access](manual-access.md). The owner saves the token in the client's private storage. Never ask for the token in chat or put it in source control.

Configuration: `~/.config/opencode/opencode.json`

Merge this entry into your user configuration, or into opencode.json at the project root. OpenCode expands {env:VERSION_COMPARE_TOKEN} from its environment. oauth: false disables automatic OAuth for this token-authenticated server.

```
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "version-compare": {
      "headers": {
        "Authorization": "Bearer {env:VERSION_COMPARE_TOKEN}"
      },
      "oauth": false,
      "type": "remote",
      "url": "https://version.compare/mcp"
    }
  }
}
```

For this manual connection, start OpenCode with VERSION_COMPARE_TOKEN available. Use opencode mcp list to check version-compare. Send the connection-check request below in a session and inspect the tool result. Do not run opencode mcp auth for a manual connection.

OpenCode remote MCP and OAuth opt-out: https://opencode.ai/docs/mcp-servers/#disabling-oauth

OpenCode configuration locations: https://opencode.ai/docs/config/#global

## Check the connection

With the owner's permission, send this request without including a token:

Find my Version Compare connection at the URL below. If I specified one, consider only that connection. If none matches, stop. If several still match, ask me which to use before calling a tool. Call only list_sites with {}. Report the sites or say the list is empty.
https://version.compare/mcp

A returned site list, including an empty list, confirms the connection. If access is refused, reconnect with OAuth or check that the client loaded its current manual token.
