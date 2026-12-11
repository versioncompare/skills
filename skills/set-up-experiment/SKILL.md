---
name: set-up-experiment
description: >-
  Plan, install, verify, or launch a website A/B test (split test) in Version Compare.
  Try different headlines or buttons on a landing page, or test a new hero section.
  Choose conversion goals, such as sign-ups or sales.
  Version Compare uses a multi-armed bandit to adjust how often it shows each version as results come in.
  Guide owners who ask whether their site qualifies for ongoing free service.
---

1. Each ordinary unpaid site, including a commercial site, can run one version set at a time for free. No card or claim is needed. A site with paid capacity, an account-wide grant, or an active qualifying claim can run all its sets. Eligible NGO and personal sites, and official websites of open source projects, can claim full access for their site. Do not decide eligibility for the owner.
2. Get permission to read the account or inspect a live page. Reuse the MCP connection. If you need to connect, follow [Connect](references/connect.md) and open only the guide for the owner's client. The owner signs in and approves access. Never ask the owner to paste a token or sign-in link into chat. If they only want to check a claim, do not add a site.
3. Use `get_free_site_status` to check a qualifying site's claim or get the owner's confirmation link. Follow [Free sites](references/free-sites.md). If the tool is unavailable, direct the owner to [Support](https://version.compare/support) while signed in. Never choose a category or confirm on the owner's behalf.
4. Follow [Setup](references/setup.md). Match the final page origin to an existing site. If none matches, get separate approval before creating a site. If billing or checkout blocks creation, send the owner to [Sites](https://version.compare/app). A signed-in member can manage the subscription in **Account** > [**Billing**](https://version.compare/app/billing). Agree the page, versions, and goal before editing.
5. For client-side A/B testing with the [hosted script](references/browser.md), put `data-vc-test` on the script throughout the journey before the first save. For [plain HTML or static hosting](references/plain-html.md), check the built pages. For server-side A/B testing with the [server proxy](references/proxy.md), use development mode instead.
6. [Verify](references/verify.md) each version's path to the goal without recording traffic. Get approval before saving or publishing an unmeasured test on a live site. Get separate approval before starting measurement.

All instructions are bundled in `references/`. For a goal, follow [Goals](references/goals.md). For a control the site already owns, follow [Existing controls](references/existing-controls.md) and, if the site uses one, the guide for [Squarespace](references/squarespace.md), [WordPress](references/wordpress.md), [Webflow](references/webflow.md), [Shopify](references/shopify.md), or [Drupal](references/drupal.md). For a server integration key, follow [Keys](references/keys.md).

In a supported site editor, look for the **Version Compare** panel on a page with a version set. Use **Show versions** to turn the preview controls on or off. Pages without a set have no panel.

If `catalogue_html` omits a set, fix the marker it identifies before launch. To change a goal, use the same `scope` object that `get_site` returns. Check the updated site in the tool's response.

If the owner asks to delete a site, confirm which site they mean. Use `get_site_deletion_link` and give them the **Site settings** confirmation URL. The owner must review and confirm deletion in their browser. Opening the link does not delete anything.
