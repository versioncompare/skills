# ChatGPT

Streamable HTTP server: https://version.compare/mcp

Match the server URL in this guide for every connection, including installed connectors and plugins. If several connections match, use the one the owner chose or ask which to use before calling a tool. Skip setup if the connection works. Leave other settings and servers unchanged. Use OAuth for a new connection.

Open [Plugins](https://chatgpt.com/plugins). Select the plus button, then **Add custom MCP server**. Use the server URL above. Choose **OAuth** and the CIMD option. Leave the client credentials blank. Create and install the plugin. The workspace must allow custom MCP servers.

If you cannot change the client settings yourself, give the steps to the owner. The owner signs in and approves access. See the [OAuth guide](oauth.md) and the [client setup guide](https://developers.openai.com/api/docs/guides/custom-mcp-server).

## Check the connection

With the owner's permission, send this request without including a token:

Find my Version Compare connection at the URL below. If I specified one, consider only that connection. If none matches, stop. If several still match, ask me which to use before calling a tool. Call only list_sites with {}. Report the sites or say the list is empty.
https://version.compare/mcp

A returned site list, including an empty list, confirms the connection. If access is refused, reconnect with OAuth or check that the client loaded its current manual token.
