# Install on plain HTML and static hosts

If the owner chooses the [hosted browser script](browser.md) for a site that serves HTML files, follow these steps. No CMS, server key, or hosting plugin is required. If the site uses the [server proxy](proxy.md), skip the hosted script and use the same version markup.

## Edit the source

1. Follow [Setup](setup.md) to agree the pages and goal. Edit the source HTML or shared layout. If the site has a build, check its output rather than editing generated files.
2. Use `script_html` from `get_site` for the script URL. Before the first save, add `data-vc-test`. Put exactly one literal external script tag as shown in the initial response `<head>` of each page in the journey, including the goal page. Never inject it with JavaScript or a tag manager.

```html
<script defer referrerpolicy="no-referrer" data-vc-test src="https://version.compare/embed/YOUR_PUBLIC_SITE_ID/embed.v2.js"></script>
```

3. Keep the existing heading level and set ID. Render each version as an element in the source HTML or layout, even below the fold. Do not add or wrap versions with JavaScript. Leave one visible without JavaScript and hide the others.

```html
<h1 data-vc id="signup-headline">
  <span data-vc-version>Join the newsletter</span>
  <span data-vc-version hidden>Get one useful tip each week</span>
</h1>
```

For an [interaction goal](goals.md), put the configured `data-vc-goal` value on the existing control. A click measures the interaction, not a completed sign-up.

## Debug locally

1. Serve the HTML over HTTP rather than opening a `file://` URL. From the public output directory, run `python3 -m http.server 8000 --bind 127.0.0.1` and open `http://127.0.0.1:8000`.
2. Check for `data-vc-test` on the served script throughout the journey. Its presence enables test mode, even with the value `false`. Neither localhost nor a hosting preview URL enables it. Before opening an unverified preview, [block measurement requests](verify.md).
3. Look for `Version Compare test: not recorded` in the browser console. The script selects a version and can read the model. It sends no impressions or goals. `await window.versionCompare.attribution()` returns `null`. The site's own forms, payments, and analytics still run. Use test services.

To select each version by hand, use a local copy of the marked HTML **without the hosted script**. Run `version-compare-proxy --development --listen 127.0.0.1:8080 --root ./dist`, replacing `./dist` with that copy's public directory. Open `http://127.0.0.1:8080` and enable **Show versions**. This [local proxy mode](https://version.compare/docs/proxy/local-development) needs no key and records no visits.

## Check what the host serves

Inspect the raw document response from the preview host. Check for the script in `<head>` and the version elements before any JavaScript runs. Follow [Verify and launch](verify.md) to check the fallback and the journey.

- Netlify: Check the [publish directory](https://docs.netlify.com/build/configure-builds/overview/#set-the-publish-directory) relative to the base directory. Inspect the built HTML on the approved pull request's [Deploy Preview](https://docs.netlify.com/deploy/deploy-types/deploy-previews/).
- Vercel: Check the project's [Output Directory](https://vercel.com/docs/builds/configure-a-build#output-directory). For plain HTML with the **Other** preset and no build step, the default is `public` if it exists, otherwise the project root. Use an existing project's [Preview deployment](https://vercel.com/docs/deployments/environments#preview-environment-pre-production). A new project's first deployment is production.
- Cloudflare Pages: Set the [build output directory](https://developers.cloudflare.com/pages/framework-guides/deploy-anything/) to the folder containing `index.html` and the assets. Check the branch's [preview deployment](https://developers.cloudflare.com/pages/configuration/preview-deployments/), not the production alias.
- GitHub Pages: Check the [publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site): branch root, `/docs`, or an Actions artefact. For a [project site](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages#types-of-github-pages-sites) at `https://owner.github.io/repo/`, include `/repo/` in asset and goal paths. To test locally, put the public output under `repo/` in an empty server root. Serve that root and open `http://127.0.0.1:8000/repo/`. The live origin is `https://owner.github.io`, without the path.

## Launch after approval

Get permission before inspecting a live page or publishing an unmeasured test. On a protected preview, the owner signs in through the browser. Do not add preview hosts or wildcard origins to enable testing. For live measurement, allow only the agreed origins. Get separate launch approval before removing `data-vc-test` throughout the journey. [Verify the release](verify.md) without adding test traffic.
