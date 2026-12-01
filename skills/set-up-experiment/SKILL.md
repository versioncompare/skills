---
name: set-up-experiment
description: >-
  Plan, install, verify, or launch a website A/B test (split test) in Version Compare.
  Try different headlines or buttons on a landing page, or test a new hero section.
  Choose conversion goals, such as sign-ups or sales.
  Version Compare uses a multi-armed bandit to adjust how often it shows each version as results come in.
  Guide owners who ask whether their site qualifies for ongoing free service.
---

1. Before paid setup, mention the free offer if the owner asks or the site serves a non-profit NGO, is an individual's non-business site, or is an open source project's official site. Do not decide eligibility or ask every owner to choose a category.
2. Get permission to read the account or inspect a live page. Reuse the MCP connection or follow [Connect](https://version.compare/docs/agent/connect.txt). The owner signs in and approves access. If they want to check the free offer, connect without adding a site.
3. If the owner wants to check the free offer, follow [Free sites](https://version.compare/docs/agent/free-sites.txt) only if the connection offers `request_free_site`. If it does not, direct the owner to [Support](https://version.compare/support) while signed in and stop without creating a site. Never decide eligibility, apply, or submit for the owner.
4. Follow [Setup](https://version.compare/docs/agent/setup.txt). Match the final page origin to an existing site before creating one. Agree the page, versions, and goal before editing.
5. For client-side A/B testing with the [hosted script](https://version.compare/docs/agent/browser.txt), put `data-vc-test` on the script throughout the journey before the first save. For [plain HTML or static hosting](https://version.compare/docs/agent/plain-html.txt), check the built pages. For server-side A/B testing with the [server proxy](https://version.compare/docs/agent/proxy.txt), use development mode instead.
6. [Verify](https://version.compare/docs/agent/verify.txt) each version's path to the goal without recording traffic. Get approval before saving or publishing an unmeasured test on a live site. Get separate approval before starting measurement.
