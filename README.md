# Version Compare

Use [Set up an experiment](skills/set-up-experiment/SKILL.md) to test alternatives on a website against a goal. Use [Review versions](skills/review-versions/SKILL.md) to compare results or schedule a private report.

## Use the skills

- In Claude, ask the installed plugin to set up an experiment or review results. Connect through the plugin's **Connectors** tab, or use `/mcp` in Claude Code.
- In Codex, select either skill from the skill picker.
- Without a plugin, copy the skill folders from `skills/` into `.claude/skills/` for Claude Code or `.agents/skills/` for Codex in your project.

Reuse your Version Compare connection if you have one. Otherwise, follow the [connection guide](https://version.compare/docs/agents). Sign in and approve access yourself. Keep credentials and sign-in links out of chat.

A non-profit NGO site, an individual's non-business site, or an open source project's official site may qualify for free service. Use [Set up an experiment](skills/set-up-experiment/SKILL.md) before approving paid setup. You decide whether the site qualifies and confirm the claim yourself. If your connection does not offer `request_free_site`, [contact Support](https://version.compare/support) while signed in.

## Data and permissions

The skills run no local scripts. Your client sends tool inputs to `https://version.compare/mcp` and receives account data and results. Inputs can include page addresses, goal settings, and markup. Version Compare can fetch public pages that you ask it to inspect.

The connection can read results and change site and goal settings across your account. Reviews are read-only. Approve setup changes before the agent makes them. Approve launch separately.

[Documentation](https://version.compare/docs) · [Support](https://version.compare/support) · [Privacy policy](https://donoharm.world/privacy-policy/version-compare/) · [Terms](https://version.compare/terms)
