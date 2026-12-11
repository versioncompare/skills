# Manage private server keys

A `key_` integration key belongs to one site. Use it only on a server for the proxy or completion reporting. It does not connect an agent to MCP. Keep keys out of browser code, source control, tool results, and chat. Reuse an existing key from deployment secret storage when possible. Neither `get_site` nor the **Installation** tab can reveal an existing secret.

## Open the site's Installation tab

OAuth cannot create, download, or revoke integration keys. Give the owner the `setup_url` from `get_site` or `create_site`. It opens **Installation**. The owner can also open the site from **Sites** and select **Installation**. Under **Integration keys**, the owner enters a key name and selects **Create integration key**. The private key appears once. The owner saves it directly in the server's secret storage. Do not request it in chat. See [Integration keys](https://version.compare/docs/integration-keys).

## Replace or revoke a key

With deployment approval, deploy the replacement and confirm its last use in `get_site`. Get explicit approval before revoking the old key. The owner does this in **Installation**. If a key is exposed, ask the owner to revoke it immediately. Do not rotate credentials for a screenshot or routine check.
