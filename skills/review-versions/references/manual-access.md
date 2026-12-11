# Connect with a manual account token

Use this only if the client cannot use OAuth or the owner explicitly requests a manual token. A `vca_` token gives access to all sites in the account. A private site key cannot connect to MCP. Use the manual configuration for your client from [Connect](connect.md).

Creating the token does not start billing. Explain that if the agent later adds a site beyond the account's paid capacity, the account may be charged immediately for the rest of the billing period.

## Access without creating a site

Ask the owner to open the token dialog under **Account** > **Access** > **Agents** (https://version.compare/app/agents). They enter a label for this agent environment and keep the **30 days** default or choose **Until revoked**. Recommend **Until revoked** for scheduled tasks that need ongoing access. Then they create the token.

The owner copies the full token and saves it directly as `VERSION_COMPARE_TOKEN` in the private client environment or a private, ignored `.env` file. They must save it before closing the dialog because they cannot see the full token again. The connection list shows the prefix followed by masking dots. Never ask for the token in chat.

A 30-day token keeps its original expiry. The owner can revoke either kind of token in **Agent connections**. Removing the member who issued it also ends access. For routine rotation, get approval for a new token and check the new connection before the owner revokes the old one. If a token is exposed, ask the owner to revoke it immediately.
