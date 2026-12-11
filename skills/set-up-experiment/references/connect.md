# Connect to Version Compare

Ask before accessing the owner's account. This plugin's connector points to https://version.compare/mcp. If several Version Compare connections match and the owner has not chosen one, ask which to use before calling a tool. On the authenticated connection, call `list_sites` with `{}`. A site list, including an empty one, confirms access.

If the owner named a site, use `get_site` to confirm its ID and allowed origins. Resolve mismatches before you write anything.

## Sign in

The owner connects through OAuth. In Claude, they open the plugin's **Connectors** tab. In Claude Code, they run `/mcp` and select `version-compare`. The owner signs in and approves access through the connector.

1. Start the connection in the client. If the client gives you an approval URL, give it to the owner. Never request the resulting redirect URL.
2. If Version Compare asks for an email address, the owner enters their own. They keep the original window open, including when it is an embedded browser.
3. The owner opens the link in their email. In the same browser profile, they select **Confirm sign-in**.
4. On a phone or in another browser profile, the Version Compare page asks for a pairing code. The owner types the code from the original window only on the Version Compare page opened from their email link. Never ask for or accept the owner's pairing code. Do not send a code to the owner or enter one for them.
5. The owner returns to the original window. It opens the consent page automatically. They check the account and client and select **Allow access** only if they agree.
6. Resume in the client. Call `list_sites` to confirm access. If access is refused, ask the owner to reconnect.

Let the owner handle sign-in and consent. Never ask the owner to paste a token or sign-in link into chat. The owner manages connections under **Account** > **Access** > [**Agents**](https://version.compare/app/agents).

For approved recurring work, the client renews access. After 90 days without renewal, or if access ends for any other reason, stop and ask the owner to reconnect.
