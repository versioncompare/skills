# Install the hosted browser script

Use this integration if the owner approves it. Keep an existing working integration unless the owner approves a migration. Do not add the hosted script to pages served through the Version Compare proxy.

## Start with measurement off

Before the first save, put `data-vc-test` on the script tag throughout the test journey. Use `script_html` from `get_site` for the public site ID and script URL.

```html
<script defer referrerpolicy="no-referrer" data-vc-test src="https://version.compare/embed/YOUR_PUBLIC_SITE_ID/embed.v2.js"></script>
```

The attribute's presence enables test mode, even with a value of `false`. On an ordinary page, the script still chooses a version normally. It may read the model, but it does not write impressions or goals. `window.versionCompare.attribution()` returns `null`. If the test page is public, normal visitors can see the alternatives without being counted. The attribute does not hide them or make the page private.

Prefer an isolated copy or draft that covers the journey. Get permission before saving or publishing an unmeasured test that visitors can see or that affects existing measurements.

When adding the flag to an existing installation, an older cached script may not recognise it. Block Version Compare measurement requests in a disposable browser until you see the test diagnostic below. Pages already open keep their original mode.

## Install on the whole journey

For plain HTML or static sites on Netlify, Vercel, Cloudflare Pages, or GitHub Pages, see [Plain HTML and static hosts](plain-html.md).

If you use a CMS, open only its guide: [Squarespace](squarespace.md), [WordPress](wordpress.md), [Webflow](webflow.md), [Shopify](shopify.md), or [Drupal](drupal.md). For buttons, links, or forms the site already owns, see [Existing controls](existing-controls.md).

Use `get_site` to check allowed origins and existing goals. Put exactly one external `<script>` tag with `src`, `defer`, and `referrerpolicy="no-referrer"` directly in the initial response `<head>` of each page that shows a version, has a goal control, or serves as a goal destination. Use the shared page layout or the single-page app shell. Never load the embed through JavaScript, a tag manager, a client-rendered component, or an after-load hook. If the CMS cannot emit the tag there, explain the constraint and ask the owner to choose a supported setup before proceeding.

Never put a private `key_` or `vca_` token in the tag. Keep the site's wider referrer policy. For Content Security Policy, allow only the required script, connection, and preview permissions. See [Browser script setup](https://version.compare/docs/script#hosted-setup) for preview script paths, nonces, and Trusted Types.

Allow the relevant origins on the same site. Link directly to the [allowed destination](https://version.compare/docs/allowed-websites) rather than a same-origin path that redirects there. The destination must run the script before leaving again. For redirect-only destinations or cross-device sign-in, capture attribution before leaving as described in [Goals](goals.md).

## Mark versions

For static, generated, CMS, and server-rendered content, write the marked container and every alternative as elements in the original HTML or the template that emits it. This includes content below the fold. Never add versions or wrap existing content with client JavaScript. If the CMS cannot emit the markup, explain the trade-off and ask the owner to approve a template change or a different test.

Keep the existing heading level and stable set ID. Put `data-vc` on the heading and `data-vc-version` on each direct child `span`. Leave one fallback visible and add `hidden` to every alternative. Do not nest sets or hide the whole set while waiting for selection. The hosted script can still show the fallback before it chooses.

If content exists only in the client, render its marked versions together on the component's normal first render. Follow the framework's hydration rules and preserve the selection on rerenders.

Before migrating live markup, match the version IDs with `catalogue_html`. It takes the intended public URL and HTML and does not record measurements. Keep set IDs and item boundaries intact when splitting large source. A stable container `id` or `data-vc-id` preserves set identity on the same page and item. Changing version markup can create new version IDs. See [Versions](https://version.compare/docs/versions) and [Dynamic pages](https://version.compare/docs/proxy/dynamic-pages) for framework-owned content.

## Check and launch

On an ordinary test page, check the browser console for `Version Compare test: not recorded`. In a recognised CMS preview, use the separate automatic **Show versions** mode if custom scripts are allowed. Use its selectors to try each alternative. Automatic preview does not protect an ordinary page opened from the editor.

The site's own links, forms, payments, and analytics still run in either mode. Use test services and an authorised browser session. On a password-protected site, use a clean URL and let the owner unlock it in the browser. Do not pass passwords to MCP or in a link.

Only after the owner approves measurement, remove `data-vc-test` from the saved script tag throughout the approved journey. Release the change. The ordinary page starts measuring after it reloads with the updated script tag. CMS editors still preview automatically. Follow [Verify and launch](verify.md) for release checks. Get approval before reloading a live page that could record a visit.
