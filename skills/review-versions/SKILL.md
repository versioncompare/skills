---
name: review-versions
description: >-
  Review a website split test in Version Compare. Compare headline conversion
  rates against the goals you set. Check whether there is enough evidence to
  retire a version, or schedule a private, read-only review.
---

1. Get permission to read the account. Reuse the MCP connection or follow [Connect](https://version.compare/docs/agent/connect.txt). If the site is unclear, use `list_sites`. Ask the owner if more than one matches.
2. Use `get_site` to confirm the goals and sets. Resolve an unclear set before reading its results. Call `get_site_stats` with the agreed `site_id` and `experiment_id`. For a whole-site review, omit `experiment_id`, even if no sets exist.
3. Compare active and archived versions in the same set with comparable goals. Report lifetime views, successes, and goal rates. Views count observations, not people. A null rate means no views. The chance-to-show estimate is not measured lift or proof of a winner.
4. Results combine successes from all goals that counted for the set. Call them sign-ups only if completed sign-up was the sole goal throughout the comparison. If the goal changed or the evidence is weak, say what the results cannot tell you. A review does not change settings or markup.

An ordinary unpaid site runs one set at a time. When its model refreshes, the selected set can change. Other sets show the author's default and record no views or goals. Do not interpret that gap as a loss. **Site settings** shows how many version sets the site can measure.

For a [private recurring review](https://version.compare/docs/agent/review.txt), agree the scope, schedule, and delivery with the owner. If the client needs a manual token, send the owner to [Manual access](https://version.compare/docs/agent/manual-access.txt). They open the token dialog under **Account** > **Access** > **Agents**. If the review needs ongoing access, ask the owner to choose **Until revoked** instead of the 30-day default. Ask them to copy and save the full token privately before closing the dialog. The connection list shows only the prefix followed by masking dots. Keep the task read-only and keep tokens out of prompts and results. If access ends, stop and notify the owner.
