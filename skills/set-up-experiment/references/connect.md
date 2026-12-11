# Connect to Version Compare

Ask before accessing the owner's account. Check that the selected connection points to https://version.compare/mcp, including for installed connectors and plugins. If several match and the owner has not chosen one, ask which to use before calling a tool. On the authenticated connection, call `list_sites` with `{}`. A site list, including an empty one, confirms access.

If the owner named a site, use `get_site` to confirm its ID and allowed origins. Resolve mismatches before you write anything.

For a new connection, use Streamable HTTP. Use `version-compare` as the server key when editing client configuration. For setup or sign-in, open only your client's guide and configure the client yourself if you can:

- [OMP](client-omp.md)
- [Codex](client-codex.md)
- [Claude Code](client-claude-code.md)
- [OpenCode](client-opencode.md)
- [Gemini CLI](client-gemini-cli.md)
- [Cursor](client-cursor.md)
- [VS Code Copilot](client-vscode-copilot.md)
- [Claude](client-claude.md)
- [ChatGPT](client-chatgpt.md)

Prefer OAuth where the client can use it. If the owner needs help with sign-in, pairing, or consent, use [OAuth](oauth.md). If the client cannot use OAuth or the owner explicitly requests a token, use [Manual access](manual-access.md). A private server integration key cannot connect a client to MCP.

Let the owner handle sign-in, consent, and secrets. Never request tokens, passwords, or sign-in links in chat. After approval, check the connection as above and carry out the authorised work yourself. For setup, continue with [Inspect a site and plan a test](setup.md).
