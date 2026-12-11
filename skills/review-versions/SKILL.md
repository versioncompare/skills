---
name: review-versions
description: >-
  Review a website split test in Version Compare. Compare headline conversion
  rates against the goals you set. Check whether there is enough evidence to
  retire a version, or schedule a private, read-only review.
---

1. Get permission to read the account. Reuse the MCP connection or follow [Connect](references/connect.md) and open only the guide for the owner's client. The owner signs in and approves access. Never ask the owner to paste a token or sign-in link into chat. If the site is unclear, use `list_sites`. Ask the owner if more than one matches.
2. Use `get_site` to confirm the goals and sets. Resolve an unclear set before reading its results. Call `get_site_stats` with the agreed `site_id` and `experiment_id`. For a whole-site review, omit `experiment_id`, even if no sets exist.
3. Compare active and archived versions in the same set with comparable goals. Report lifetime views, successes, and goal rates. Views count observations, not people. A null rate means no views. The chance-to-show estimate is not measured lift or proof of a winner.
4. Results combine successes from all goals that counted for the set. Call them sign-ups only if completed sign-up was the sole goal throughout the comparison. If the goal changed or the evidence is weak, say what the results cannot tell you. A review does not change settings or markup.

For a one-off review, follow [Review](references/review.md).

An ordinary unpaid site runs one set at a time. When its model refreshes, the selected set can change. Other sets show the author's default and record no views or goals. Do not interpret that gap as a loss. **Site settings** shows how many version sets the site can measure.

For a [private recurring review](references/review.md), agree the scope, schedule, and delivery with the owner. The owner connects through OAuth where the client supports it. Keep the task read-only. If access ends, stop and notify the owner.
