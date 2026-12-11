# Codex

Match the server URL in this guide for every connection, including installed connectors and plugins. If several connections match, use the one the owner chose or ask which to use before calling a tool. Skip setup if the connection works. Leave other settings and servers unchanged.

Prefer OAuth if the client supports it. For a manual token, follow [Manual access](manual-access.md). The owner saves the token in the client's private storage. Never ask for the token in chat or put it in source control.

Configuration: `~/.codex/config.toml`

Add this table to your user configuration. Codex CLI and the IDE extension share it. To switch from a manual token to OAuth, remove bearer_token_env_var and any Authorization header from this entry. To keep a manual token, retain bearer_token_env_var = "VERSION_COMPARE_TOKEN" and start Codex with that variable available. Do not run the OAuth login command for that token connection.

```
[mcp_servers.version-compare]
url = "https://version.compare/mcp"
```

For OAuth, run codex mcp login version-compare. For scheduled reviews, run codex mcp login version-compare --scopes mcp,offline_access instead. Approve access in the window where you started. In Codex, open /mcp to find version-compare and send the connection-check request below.

Email sign-in and consent: [OAuth](oauth.md)

Codex MCP configuration: https://developers.openai.com/codex/mcp/

## Check the connection

With the owner's permission, send this request without including a token:

Find my Version Compare connection at the URL below. If I specified one, consider only that connection. If none matches, stop. If several still match, ask me which to use before calling a tool. Call only list_sites with {}. Report the sites or say the list is empty.
https://version.compare/mcp

A returned site list, including an empty list, confirms the connection. If access is refused, reconnect with OAuth or check that the client loaded its current manual token.
