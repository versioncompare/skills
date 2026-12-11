# VS Code / GitHub Copilot

Match the server URL in this guide for every connection, including installed connectors and plugins. If several connections match, use the one the owner chose or ask which to use before calling a tool. Skip setup if the connection works. Leave other settings and servers unchanged.

Prefer OAuth if the client supports it. For a manual token, follow [Manual access](manual-access.md). The owner saves the token in the client's private storage. Never ask for the token in chat or put it in source control.

Configuration: `~/.copilot/mcp-config.json (or $COPILOT_HOME/mcp-config.json)`

For the Copilot harness, merge this portable configuration into your personal MCP file. It uses mcpServers and ${VERSION_COMPARE_TOKEN}, not the servers and ${env:NAME} syntax of .vscode/mcp.json. Supply the token in the environment of the host making the connection, including the remote host or container for remote sessions. Fully restart VS Code after changing its environment. Copilot does not forward servers requiring VS Code input prompts and cannot read a prompted token from VS Code SecretStorage into this header.

```
{
  "mcpServers": {
    "version-compare": {
      "headers": {
        "Authorization": "Bearer ${VERSION_COMPARE_TOKEN}"
      },
      "type": "http",
      "url": "https://version.compare/mcp"
    }
  }
}
```

Select Copilot in the Session Target dropdown. Open Chat: Open Customizations from the Command Palette, then MCP Servers, and check version-compare. Make its tools available under Tools. Send the connection-check request below and expand the list_sites tool call to inspect the returned result.

VS Code connection and first-call checks: https://code.visualstudio.com/docs/agent-customization/mcp-servers

Copilot portable configuration and secret handling: https://code.visualstudio.com/docs/agents/reference/mcp-configuration#environment-variable-references

## Check the connection

With the owner's permission, send this request without including a token:

Find my Version Compare connection at the URL below. If I specified one, consider only that connection. If none matches, stop. If several still match, ask me which to use before calling a tool. Call only list_sites with {}. Report the sites or say the list is empty.
https://version.compare/mcp

A returned site list, including an empty list, confirms the connection. If access is refused, reconnect with OAuth or check that the client loaded its current manual token.
