---
name: set-up-experiment
description: >-
  Plan, install, verify, or launch a website A/B test (split test) in Version Compare.
  Try different headlines or buttons on a landing page, or test a new hero section.
  Choose conversion goals, such as sign-ups or sales.
  Version Compare uses a multi-armed bandit to adjust how often it shows each version as results come in.
  Guide owners who ask whether their site qualifies for ongoing free service.
---

Use the instructions in `references/`. Do not fetch instructions at runtime. External documentation links are for the owner.

1. Follow [Setup](references/setup.md). Identify the site, CMS or framework, environment, and existing installation from the project and what the owner shared. For a read-only request, [review the setup or results](references/review.md) without making changes.
2. Get permission before reading the account or inspecting a live page. Reuse the MCP connection. If you need to connect, follow [Connect](references/connect.md) and open only the guide for the owner's client. The owner signs in and approves access. Never ask for tokens or sign-in links in chat.
3. Match the final page origin and any supplied site ID to an existing site. If none matches, get separate approval before creating one. Agree on the page, versions, goal, and integration before editing.
4. Keep a working integration unless the owner approves a migration. For a new installation, prefer the [server proxy](references/proxy.md) if the host can run it and keep personalised HTML out of shared caches. Test in development mode. Never add the hosted script to a proxied page.
5. If you use the [hosted script](references/browser.md), put its tag with `defer` directly in the initial HTML `<head>`. Include it once per page or app shell. Never load it through another script or a tag manager. Add `data-vc-test` throughout the journey before the first save.
6. On [static](references/plain-html.md) or server-rendered pages, include every version in the source HTML or template. Never create or wrap them later with JavaScript. For client-only content, include the versions in the component's first render. If the platform prevents this, explain the flicker risk and agree on another approach first.
7. [Verify](references/verify.md) the original HTML response before JavaScript runs, then check each version's path to the goal without recording traffic. Get approval before saving a test on a live site. Ask separately before publishing, starting measurement, or attempting a real transaction.

Each ordinary unpaid site, including a commercial site, can run one version set at a time for free. No card or claim is needed. A site with paid capacity, an account-wide grant, or an active qualifying claim can run all its sets. If billing or checkout blocks creation, send the owner to [Sites](https://version.compare/app). A signed-in member can manage the subscription in **Account** > [**Billing**](https://version.compare/app/billing).

Eligible NGO and personal sites, and official websites of open source projects, can claim full access for their site. For a claim check, do not add a site. Follow [Free sites](references/free-sites.md) and use `get_free_site_status` to check the claim or get the owner's confirmation link. If the tool is unavailable, direct the owner to [Support](https://version.compare/support) while signed in. Never decide eligibility, choose a category, or confirm on the owner's behalf.

For a goal, follow [Goals](references/goals.md). For a control the site already owns, follow [Existing controls](references/existing-controls.md) and, if the site uses one, the guide for [Squarespace](references/squarespace.md), [WordPress](references/wordpress.md), [Webflow](references/webflow.md), [Shopify](references/shopify.md), or [Drupal](references/drupal.md). For a server integration key, follow [Keys](references/keys.md).

In a supported site editor, look for the **Version Compare** panel on a page with a version set. Use **Show versions** to turn the preview controls on or off. Pages without a set have no panel.

If `catalogue_html` omits a set, fix the marker it identifies before launch. To change a goal, use the same `scope` object that `get_site` returns. Check the updated site in the tool's response.

If the owner asks to delete a site, confirm which site they mean. Use `get_site_deletion_link` and give them the **Site settings** confirmation URL. The owner must review and confirm deletion in their browser. Opening the link does not delete anything.
