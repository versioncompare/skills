# Review results or schedule a review

A review request is read-only. Ask before accessing the account or inspecting a live page. Use the agreed site, sets, and pages. Reuse authenticated MCP or follow [Connect](connect.md). Read `get_site` to confirm the site, allowed origins, and current goals. Do not edit or launch as part of a review.

## Assess the evidence

1. Call `get_site_stats` with `site_id` and the existing `experiment_id` for each set in scope. Omit the set ID only when the whole site is in scope. Read all active and archived versions and their current goal definitions and scopes. See [Versions](https://version.compare/docs/versions) for field meanings and estimate limits.
2. Compare versions only within the same set and with comparable goal coverage and criteria. Use recorded exposure and success counts with the goal rate. A null rate means no recorded views. Views are observations, not page loads or unique people. Counts are lifetime totals and can include earlier goal criteria. Check activity dates and current configuration. The data does not show per-goal counts, time series, or measured lift. The chance-to-show estimate does not prove a winner.
3. Inspect the authorised live markup without recording visits. Use `inspect_installation` and `catalogue_html` to match current markup to IDs. Recorded pages and versions may no longer be live. For a proxy, a non-measuring preview from `create_proxy_preview` can retrieve selected HTML without adding observations. Get separate approval before issuing a preview grant.
4. Recommend retirement only if the shortfall matters for the agreed goal and the data supports that conclusion despite uncertainty. Show exposures, successes, and rates for the alternatives. If volume or comparability is weak, say what is missing and keep collecting.

If a site has low activity, ask the owner to check its access in **Site settings** before treating it as a tracking problem. On the one-set limit for ordinary unpaid sites, unselected sets show the author's default and collect no new results.

Archiving preserves history. It does not stop serving or measuring a version, and a new view restores an archived row. To retire a version, identify the page or template, the set, and the exact markup. Offer the change for separate approval. An approved change removes only that markup and keeps a visible fallback and the remaining IDs intact. Never fabricate evidence.

## Schedule a private review

Suggest a monthly review. Create a private recurring task only if the client supports it and the owner approves its cadence, scope, and delivery. Keep its instructions read-only because the connection can access the whole account. The task must never edit the site, remove versions, or create or replace credentials.

Reuse an OAuth connection that the client can renew. If it renews only when the task runs, a monthly schedule leaves room for one missed review. If the client needs a manual token, direct the owner to **Account** > **Access** > [**Agents**](https://version.compare/app/agents). Recommend a named token that lasts until revoked. New access needs separate owner approval. Load the token from the client's private environment or secret store. Keep it out of the task prompt and results.

Have the task use the same evidence and retirement criteria as a one-off review. It reports what it found, what still needs data, and any specific edits for separate approval. If access expires, is revoked, or is refused, stop and tell the owner. If scheduling or private access is unavailable, offer a manual reminder or checklist.
