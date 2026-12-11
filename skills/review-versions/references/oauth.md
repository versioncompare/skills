# Sign in and approve OAuth access

Set up OAuth at https://version.compare/mcp with no bearer token or `Authorization` header. Where the client asks for a registration method, use a public Client ID Metadata Document (CIMD). Use the steps for your client in [Connect](connect.md). Do not ask for a client secret or for a manual token to complete OAuth.

1. Start the connection in the client. If the client gives you an approval URL, give it to the owner. Never request the resulting redirect URL.
2. If Version Compare asks for an email address, the owner enters their own. They keep the original window open, including when it is an embedded browser.
3. The owner opens the link in their email. In the same browser profile, they select **Confirm sign-in**.
4. On a phone or in another browser profile, the Version Compare page asks for a pairing code. The owner types the code from the original window only on the Version Compare page opened from their email link. This confirms pairing without signing them in there. Never ask for or accept the owner's pairing code. Do not send a code to the owner or enter one for them.
5. The owner returns to the original window. It opens the consent page automatically. If JavaScript is off, the owner can use the option to continue. They check the account and client and select **Allow access** only if they agree.
6. Resume in the client. Call `list_sites` to confirm access. If access is refused, ask the owner to reconnect. Do not extract the client's OAuth token or request the email sign-in link.

Ordinary sign-in and invitations do not use OAuth pairing. Manual onboarding uses a separate connection code.

For approved recurring work, use a client that can renew access. A new or renewed connection has no fixed end date while the client renews it. After 90 days without renewal, stop and ask the owner to reconnect.
