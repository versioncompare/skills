# Version Compare

Use [Set up an experiment](skills/set-up-experiment/SKILL.md) to test alternatives on a website against a goal. Use [Review versions](skills/review-versions/SKILL.md) to compare results or schedule a private report.

## Use the skills

- In Claude, ask the installed plugin to set up an experiment or review results. Connect through the plugin's **Connectors** tab, or use `/mcp` in Claude Code.
- In Codex, select either skill from the skill picker.
- Without a plugin, copy the skill folders from `skills/` into `.claude/skills/` for Claude Code or `.agents/skills/` for Codex in your project.

Reuse your Version Compare connection if you have one. Otherwise, ask your agent to connect. Each skill bundles a connection guide for Claude, Claude Code, Codex, ChatGPT, Cursor, Gemini CLI, OpenCode, OMP, and VS Code Copilot. You can also follow the [connection guide](https://version.compare/docs/agents). Sign in and approve access yourself. Manage connections under **Account** > **Access** > [**Agents**](https://version.compare/app/agents). Keep credentials and sign-in links out of chat.

Any ordinary unpaid website can test one version set at a time. A non-profit NGO site, an individual's non-business site, or an open source project's official website may qualify to run all its sets for free. To check a claim, ask your agent to use `get_free_site_status`. Only you can confirm eligibility. If the tool is unavailable, [contact Support](https://version.compare/support) while signed in.

## Data and permissions

All instructions the skills use are bundled in this plugin. The skills don't fetch instructions at runtime. The skills run no local scripts. Your client sends tool inputs to `https://version.compare/mcp` and receives account data and results. Inputs can include page addresses, goal settings, and markup. Version Compare can fetch public pages that you ask it to inspect.

The connection can read results and change site and goal settings across your account. Reviews are read-only. Approve setup changes before the agent makes them. Approve launch separately.

If you ask to delete a site, your agent can give you a link to its **Site settings**. You must enter the site name and confirm in your browser. The agent cannot delete the site for you.

[Documentation](https://version.compare/docs) · [Support](https://version.compare/support) · [Privacy policy](https://donoharm.world/privacy-policy/version-compare/) · [Terms](https://version.compare/terms)
