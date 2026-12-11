# OMP

Match the server URL in this guide for every connection, including installed connectors and plugins. If several connections match, use the one the owner chose or ask which to use before calling a tool. Skip setup if the connection works. Leave other settings and servers unchanged.

Prefer OAuth if the client supports it. For a manual token, follow [Manual access](manual-access.md). The owner saves the token in the client's private storage. Never ask for the token in chat or put it in source control.

Configuration: `.omp/mcp.json in your project`

Keep VERSION_COMPARE_TOKEN in the project's ignored .env file, readable only by you. This example uses Node.js 22 or later to parse that file without executing it or copying its contents into configuration. OMP runs the header command in the project directory and uses its output privately as the Authorization header. Do not run the command in chat or paste its output.

```
{
  "mcpServers": {
    "version-compare": {
      "headers": {
        "Authorization": "!node -e 'const t=require(\"node:util\").parseEnv(require(\"node:fs\").readFileSync(\".env\",\"utf8\")).VERSION_COMPARE_TOKEN;if(!/^vca_[A-Za-z0-9_-]+$/.test(t||\"\"))process.exit(1);process.stdout.write(\"Bearer \"+t)'"
      },
      "type": "http",
      "url": "https://version.compare/mcp"
    }
  }
}
```

After saving configuration changes, run /mcp reload, then /mcp test version-compare. Send the connection-check request below. After replacing the token in .env, restart OMP to discard cached header-command output. This connection does not use /mcp reauth.

OMP MCP configuration: https://github.com/can1357/oh-my-pi/blob/main/docs/mcp-config.md

## Check the connection

With the owner's permission, send this request without including a token:

Find my Version Compare connection at the URL below. If I specified one, consider only that connection. If none matches, stop. If several still match, ask me which to use before calling a tool. Call only list_sites with {}. Report the sites or say the list is empty.
https://version.compare/mcp

A returned site list, including an empty list, confirms the connection. If access is refused, reconnect with OAuth or check that the client loaded its current manual token.
