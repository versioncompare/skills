---
name: set-up-experiment
description: Plan, install, verify, or launch a Version Compare website experiment.
---

1. Get permission to read the account or inspect a live page. Reuse the MCP connection. If needed, follow [Connect](https://version.compare/docs/agent/connect.txt). The owner signs in and approves access.
2. Follow [Setup](https://version.compare/docs/agent/setup.txt). Match the final page origin to an existing site before creating one. Agree the page, versions, and goal before editing.
3. For the [hosted script](https://version.compare/docs/agent/browser.txt), including on plain HTML and static hosts, put `data-vc-test` on the script throughout the journey before the first save. For the [server proxy](https://version.compare/docs/agent/proxy.txt), use development mode instead.
4. [Verify](https://version.compare/docs/agent/verify.txt) each version's path to the goal without recording traffic. Get approval before saving or publishing an unmeasured test on a live site. Get separate approval before starting measurement.
