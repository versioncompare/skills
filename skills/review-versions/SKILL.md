---
name: review-versions
description: >-
  Review a split test in Version Compare. Compare conversion rates or check
  which headline received credit for more sign-ups. Assess whether the evidence
  supports retiring a version, or schedule a private, read-only review.
---

1. Get permission to read the account. Reuse the MCP connection or follow [Connect](https://version.compare/docs/agent/connect.txt). If the site is unclear, use `list_sites`. Ask the owner if more than one matches.
2. Use `get_site` to confirm the goals and sets. Resolve an unclear set before reading its results. Call `get_site_stats` with the agreed `site_id` and `experiment_id`. For a whole-site review, omit `experiment_id`, even if no sets exist.
3. Compare active and archived versions in the same set with comparable goals. Report lifetime views, successes, and goal rates. Views count observations, not people. A null rate means no views. The chance-to-show estimate is not measured lift or proof of a winner.
4. If the evidence is weak or the goal changed, say what the comparison lacks. A review does not change settings or markup.

For a [private recurring review](https://version.compare/docs/agent/review.txt), agree the scope, schedule, and delivery with the owner. Keep the task read-only. If access ends, stop and notify the owner.
