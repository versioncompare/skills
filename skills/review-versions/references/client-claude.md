# Claude

Streamable HTTP server: https://version.compare/mcp

Match the server URL in this guide for every connection, including installed connectors and plugins. If several connections match, use the one the owner chose or ask which to use before calling a tool. Skip setup if the connection works. Leave other settings and servers unchanged. Use OAuth for a new connection.

For Claude chat, Claude Desktop, or Cowork, add a custom connector named Version Compare with the server URL above. Use Claude's detected OAuth settings. If prompted, have the owner choose **Sign in now** and **Use Claude's published identity**. Leave request headers and the client secret blank. On Team or Enterprise, an authorised administrator first adds the connector to the organisation.

If you cannot change the client settings yourself, give the steps to the owner. The owner signs in and approves access. See the [OAuth guide](oauth.md) and the [client setup guide](https://claude.com/docs/connectors/custom/add-unlisted).

## Check the connection

With the owner's permission, send this request without including a token:

Find my Version Compare connection at the URL below. If I specified one, consider only that connection. If none matches, stop. If several still match, ask me which to use before calling a tool. Call only list_sites with {}. Report the sites or say the list is empty.
https://version.compare/mcp

A returned site list, including an empty list, confirms the connection. If access is refused, reconnect with OAuth or check that the client loaded its current manual token.
