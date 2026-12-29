# KumiQ plugin for Claude Code

> **Alpha.** This plugin is in early testing. It needs a KumiQ account, and its behavior may change between versions. See [Alpha limitations](#alpha-limitations).

[KumiQ](https://www.kumiq.app) keeps your company's standards and workflows in one place. This plugin connects Claude Code to KumiQ, so Claude can look up the standards and workflows that apply to a task before it starts: changing code, writing a campaign brief, preparing a budget or drafting a people policy.

KumiQ provides engineering standards. For marketing, finance and HR, KumiQ provides two baseline standards (keeping credentials out of shared work, and sharing personal or confidential information only with its intended audience), the task types and a default workflow with a review stage; your company adds its other standards and skills in the KumiQ dashboard.

## What the plugin provides

- **The KumiQ MCP server.** Claude can call these tools:
  - `get_standards`: the standards that apply to the kind of work (for example a bug fix, a config change or docs), plus guidance on which workflow to follow.
  - `get_standard`: one standard in full.
  - `list_workflow_skills` and `get_workflow_skill`: your company's workflow skills for each stage of the work. Engineering workflows have specification, planning, implementation and review stages. Marketing, finance and HR get a default workflow with two stages: implementation, which has no KumiQ skills, so your company adds its own; and review, where KumiQ's `work-reviewer` skill by default checks the finished work against the requirements and your company's standards. When several workflows apply, each has a description of the work it is for.
  - `list_standard_companies` and `list_company_standards`: your company and its current standards, read-only. Company users see only their own company and the standards of their domains; KumiQ staff can choose any company.
  - `report_review`: records the result of a finished review in your company's KumiQ metrics: the verdict, the number of findings in each group and the standards the review checked. It's the only tool that writes data, and it never receives code, the reviewed work or finding text. KumiQ's review skills (`code-reviewer` for engineering, `work-reviewer` by default for marketing, finance and HR) end with this step, once per review, so every domain's review results appear in the KumiQ dashboard the same way.
- **Guidance from the KumiQ server.** When the server connects, it explains how its tools work: a task is covered by your company's standards only once `get_standards` has retrieved them for it. The guidance is advice only and blocks nothing.

Standards and workflows are grouped by domain: engineering, marketing, finance and HR. You get only those of the domains KumiQ assigned to your account, so a marketing user doesn't receive engineering standards.

The tools appear in Claude Code as `mcp__plugin_kumiq_kumiq__<tool>`.

## Requirements

- [Claude Code](https://code.claude.com/docs).
- A KumiQ account that belongs to a company. An account without a company can sign in but can't connect. KumiQ assigns domains (engineering, marketing, finance or HR); an account without one gets engineering. If you also do engineering work, ask for both domains: once an account has a domain, it no longer gets engineering by default. No account yet? [Request access](https://www.kumiq.app/contact) and mention the Claude Code plugin. We reply within 2 business days.
- Access that KumiQ has granted to that account, on a paid subscription or a free trial, alpha, beta or pilot program, or under another written agreement with KumiQ, and use under the terms KumiQ provides for it. The plugin's [license](#license) requires it to install and use the plugin.

## Install

KumiQ is listed in Claude's directory:

- **The plugin:** [KumiQ in Claude's directory](https://claude.ai/customize/plugins/id/f909ea48-14b4-4ce2-b481-054e4617a0ae%40anthropic-plugin-directory). Add it there, then restart Claude Code. This needs Claude Code 2.1.273 or later, signed in with your claude.ai account. On an older version, or if you sign in with an API key or a token, install it from this repository's marketplace as described below. Install it from one source only, not both.
- **The connector**, for claude.ai and Claude Desktop: [KumiQ connector](https://claude.ai/directory/connectors/kumiq-app). It connects to the same KumiQ server, `https://mcp.kumiq.app/mcp`. If you add the connector and also use the plugin, sign in to the connector: while it isn't signed in, it can hide the plugin's tools in Claude Code.

If you use KumiQ's internal plugin, remove it and its marketplace first. Both use the name `kumiq` and provide the same tool names, so having both causes conflicts.

Removing the marketplace also removes every other plugin you installed from it. Run `/plugin` first and check the **Installed** tab for other plugins from the `kumiq` marketplace. If your `~/.claude/settings.json` lists the internal marketplace under `extraKnownMarketplaces`, delete its `kumiq` entry first. Otherwise adding this marketplace fails because its source doesn't match that entry. Then run:

```text
/plugin uninstall kumiq@kumiq
/plugin marketplace remove kumiq
```

To install from this repository's marketplace, add it in a Claude Code session and install the plugin:

```text
/plugin marketplace add KumiQ/KumiQ-Plugin
/plugin install kumiq@kumiq
```

Or from your shell:

```bash
claude plugin marketplace add KumiQ/KumiQ-Plugin
```

```bash
claude plugin install kumiq@kumiq
```

Then run `/reload-plugins`, or start a new session.

If KumiQ is also added as a connector in claude.ai, sign in to the connector too, or remove it. While a claude.ai KumiQ connector is added but not signed in, Claude Code can use it instead of the plugin's server, and no KumiQ tools appear (see [Troubleshooting](#troubleshooting)).

## Sign in

The plugin uses Claude Code's built-in OAuth sign-in. You don't need an API key.

1. In a Claude Code session, run `/mcp`.
2. Select the plugin's server, `plugin:kumiq:kumiq`, then choose to authenticate.
3. Sign in to KumiQ in the browser window that opens.

Or sign in from your shell:

```bash
claude mcp login plugin:kumiq:kumiq
```

The browser sends you back to Claude Code at `http://localhost:19271/callback`. KumiQ registers only this port, so port **19271** must be free while you sign in. If sign-in fails because the port is in use, close the program using it and try again. On macOS or Linux, `lsof -i :19271` shows which program that is.

Claude Code stores your sign-in in your system keychain (macOS) or its credentials file, and refreshes it when it expires.

## Use

Start working as usual. Claude can call `get_standards` when a task needs your company's standards. You can also ask for it directly, for example:

```text
Get the KumiQ standards for this bug fix before you start.
```

```text
Get the KumiQ standards and workflow for this product launch campaign before you draft it.
```

If your account is in the marketing domain, KumiQ returns its two baseline standards for marketing plus the marketing standards and skills your company added in the KumiQ dashboard. When the draft is done, the default review stage checks it against the requirements and those standards.

## Update

If you have only the copy from Claude's directory, new versions reach you after the directory approves them, so they can arrive later than here. You don't need the steps below. They're for the install from this repository's marketplace.

Claude Code doesn't auto-update third-party marketplaces by default. To get a new version:

- In a session, run `/plugin`, open the **Marketplaces** tab, select `kumiq` and choose **Update marketplace**. Or turn on auto-update for it there.
- Or from your shell, refresh the marketplace listing first, then update the plugin:

  ```bash
  claude plugin marketplace update kumiq
  ```

  ```bash
  claude plugin update kumiq@kumiq
  ```

See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Alpha limitations

- **No edit enforcement.** The alpha only advises Claude to retrieve standards. It doesn't block edits made without them. Enforcement is planned for a later update.
- **Review metrics only.** The only usage data is the result of each finished review, sent with the `report_review` tool. [PRIVACY.md](PRIVACY.md) describes exactly what it sends. The plugin itself collects no other usage data.
- **Claude Code only.** The plugin doesn't support other AI coding agents yet. For claude.ai and Claude Desktop, use the [connector](#install).

## Troubleshooting

| Problem | What to do |
| :- | :- |
| `plugin:kumiq:kumiq` shows as needing authentication in `/mcp` | Your sign-in is missing or expired. Sign in again from `/mcp`. If it still needs authentication right after sign-in succeeds, see the next row. |
| Sign-in succeeds, but the server immediately needs authentication again | Your KumiQ account isn't linked to a company yet, so KumiQ refuses the connection. Signing in again won't help. [Contact KumiQ](https://www.kumiq.app/contact) to have your account linked. |
| Sign-in fails with a port or redirect error | Free port 19271 (see [Sign in](#sign-in)), then try again. |
| You get engineering standards for marketing, finance or HR work | Your account isn't in that KumiQ domain yet, and an account without a domain gets engineering. [Contact KumiQ](https://www.kumiq.app/contact) to have it added to the domain. If you also do engineering work, ask for both domains: once an account has a domain, it no longer gets engineering by default. The change applies when your sign-in next refreshes, or right away after `claude mcp login plugin:kumiq:kumiq`. |
| Tools fail with 401 | Your sign-in is no longer valid. Sign in again from `/mcp`. |
| The `plugin:kumiq:kumiq` server can't connect | Check your network connection to `https://mcp.kumiq.app`. Run `/mcp` to see the server's status. |
| Tool names conflict or appear twice | Uninstall KumiQ's internal `kumiq` plugin. See [Install](#install). |
| The version from Claude's directory isn't loaded, or the plugin stays on an old version | You probably have two copies. Run `claude plugin list`: `kumiq@synced` is the copy from Claude's directory, and `kumiq@kumiq` is the one from a marketplace. When both are on, Claude Code loads the marketplace copy, which doesn't update by itself by default. To use the directory copy, run `/plugin uninstall kumiq@kumiq` and restart Claude Code. |
| No KumiQ tools, and the session uses a claude.ai KumiQ connector (for example `claude.ai KumiQ`, needing authentication) instead of `plugin:kumiq:kumiq` | KumiQ is also added as a connector in claude.ai and the connector isn't signed in. Claude Code can then use the connector instead of the plugin's server, even when `claude mcp list` shows `plugin:kumiq:kumiq` as connected. Sign in to the connector in claude.ai, or remove it, then restart Claude Code. If the plugin's server is turned off in `/plugin`, turn it back on too. |

## Feedback

This is an alpha, and we want to hear what works and what doesn't. [Open an issue](https://github.com/KumiQ/KumiQ-Plugin/issues) for bugs, confusing steps or ideas. Issues are public, so don't include your company's standards, code or anything confidential. Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## Privacy and security

- [PRIVACY.md](PRIVACY.md) explains what the plugin sends and where.
- [SECURITY.md](SECURITY.md) explains how to report a vulnerability.

This repository contains configuration and documentation only. KumiQ's standards and the server's logic stay on KumiQ's servers.

## License

The plugin is licensed under the [KumiQ Proprietary License](LICENSE). Installing and using it needs a KumiQ account that KumiQ has granted access to, on a paid subscription or a free trial, alpha, beta or pilot program, or another written agreement with KumiQ. Versions 0.1.0 to 0.1.2 were released under the MIT License.
