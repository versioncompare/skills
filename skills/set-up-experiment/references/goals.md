# Configure a goal

Agree what success means before editing a site or changing its goals. Use an authorised MCP connection to read `get_site`. Reuse a matching goal. Check its kind, target, scope, and origin where applicable. When you need a change, configure it yourself within the owner's approval.

## Choose what to count

- **Page**: Use a real destination, such as a purchase confirmation. `add_goal` takes `site_id`, `title`, `kind: "page"`, `target: "/thanks"`, the allowed `origin` for a relative path, and `scope`. The destination needs the chosen integration even when it contains no variants. A page load or history API pathname change counts. Query strings and fragments do not. Submitting a form alone is not a page goal.
- **Interaction**: Use an actual button or link for an on-page action. Set `kind: "interaction"` and match `target` exactly to the control's `data-vc-goal`, such as `show-details`. Keep its normal action and keyboard behaviour. Only use the click if that is the outcome the owner wants to measure. See [Existing controls](existing-controls.md) for existing CMS buttons, links, and forms.
- **Completion**: Use `kind: "completion"` and a stable event name as the `target` if a server must confirm success. Public browser tracking requests cannot report it. Upgrade every participating proxy first. For one-way journeys, upgrade destination proxies before sources so they can accept current grants. Keep the [private key](keys.md) on the server.

For completion, capture `await window.versionCompare.attribution()` before leaving for OAuth or email sign-in. Store the non-null opaque context with the pending operation. Do not put it in email links, logs, or analytics.

After the operation commits, send `POST /api/integration/completions` from the server with the private integration bearer. Include `goal`, `attribution`, a stable `event_id`, and the matching public `item_id` or `null` in the [JSON body](https://version.compare/docs/goals#server-completion). Retry with the identical payload. Use the existing job or outbox if reporting must not delay navigation. Do not include personal data in event or item IDs, goal names, paths, or marked content.

For the same interaction across many products, use one agreed site-wide goal. Put each public `data-vc-item` on the wrapper containing that item's set and control, or put the matching ID directly on an external control. Do not use customer IDs. Only observed versions for the matching item can receive credit.

## Set the scope

Use `{"scope":"site"}` only if the owner agrees that the goal applies to all version sets. For selected sets, use `{"scope":"experiments","experiments":["experiment_ID_FROM_GET_SITE"]}` with one or more discovered IDs from `get_site`. If the goal must apply only to a new set, agree on the rollout first. After approved launch and discovery through real traffic, read its ID from `get_site` and configure the scoped goal. Do not temporarily add a site-wide goal or fabricate observations for discovery. Past measurements are not recalculated when a goal changes.

To correct a goal, use `update_goal` with `site_id`, `goal_id`, and the same fields as `add_goal`. Preserve fields outside the agreed change. Explain effects on other sets before asking for approval. Updating retains the goal ID and history. `remove_goal` requires approval and the site and goal IDs. Do not delete and recreate a goal to correct it.

`add_goal`, `update_goal`, and `remove_goal` return the updated public site setup in the same form as `get_site`. Check the returned `goals`. For a new goal, use the matching goal's `id` from that list.

## Check without recording a goal

In a recognised CMS preview, use **Show versions** to exercise each alternative. Match the preview's local signals and the published path to the configured goal. On ordinary pages, put `data-vc-test` on the external hosted script throughout the test journey before its first save. It keeps normal selection and may read the model, but writes no impressions or goals. Both modes return null attribution and leave the site's own actions enabled. Use test forms or payment services. Do not report completions to the live service from tests, including any job or callback. Follow [Verify and launch](verify.md) before removing the attribute and reloading ordinary pages.
