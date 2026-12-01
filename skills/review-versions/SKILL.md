---
name: review-versions
description: Compare Version Compare results, assess whether to retire an alternative, or schedule a read-only review.
---

1. Get permission to read the account. Reuse the MCP connection or follow [Connect](https://version.compare/docs/agent/connect.txt). Use `get_site` to confirm the goals, then `get_site_stats` with the `site_id` and `experiment_id`.
2. Compare active and archived versions in the same set with comparable goals. Report lifetime views, successes, and goal rates. Views count observations, not people. A null rate means no views. The chance-to-show estimate is not measured lift or proof of a winner.
3. If the evidence is weak or the goal changed, say what the comparison lacks. A review does not change settings or markup.

For a [private recurring review](https://version.compare/docs/agent/review.txt), agree the scope, schedule, and delivery with the owner. Keep the task read-only. If access ends, stop and notify the owner.
