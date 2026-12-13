# KumiQ plugin for Claude Code

> **Alpha.** This plugin is in early testing. It needs a KumiQ account, and its behavior may change between versions. See [Alpha limitations](#alpha-limitations).

[KumiQ](https://www.kumiq.app) keeps your company's standards and workflows in one place. This plugin connects Claude Code to KumiQ, so Claude can look up the standards that apply to a task before it changes your code.

KumiQ brings your organization's standards and workflows to every department, starting with engineering.

## What the plugin provides

- **The KumiQ MCP server.** Claude can call these tools:
  - `get_standards`: the standards that apply to the kind of work (for example a bug fix, a config change or docs), plus guidance on which workflow to follow.
  - `get_standard`: one standard in full.
  - `list_workflow_skills` and `get_workflow_skill`: your company's workflow skills for each stage of the work (specification, planning, implementation, review).
  - `list_standard_companies` and `list_company_standards`: your company and its current standards, read-only. Company users see only their own company; KumiQ staff can choose any company.
  - `report_review`: records the result of a finished code review in your company's KumiQ metrics: the verdict, the number of findings in each group and the standards the review checked. It's the only tool that writes data, and it never receives code or finding text. Your company's code-reviewer workflow skill asks Claude to call it once at the end of a review.
- **Guidance from the KumiQ server.** When the server connects, it tells Claude when to call `get_standards`: a task is covered by your company's standards only once they have been retrieved for it. The guidance is advice only and blocks nothing.

The tools appear in Claude Code as `mcp__plugin_kumiq_kumiq__<tool>`.

## Requirements

- [Claude Code](https://code.claude.com/docs).
- A KumiQ account that belongs to a company. An account without a company can sign in but can't connect. No account yet? [Request access](https://www.kumiq.app/contact) and mention the Claude Code plugin. We reply within 2 business days.
- Access that KumiQ has granted to that account, on a paid subscription or a free trial, alpha, beta or pilot program, or under another written agreement with KumiQ, and use under the terms KumiQ provides for it. The plugin's [license](#license) requires it to install and use the plugin.

## Install

If you use KumiQ's internal plugin, remove it and its marketplace first. Both use the name `kumiq` and provide the same tool names, so having both causes conflicts.

Removing the marketplace also removes every other plugin you installed from it. Run `/plugin` first and check the **Installed** tab for other plugins from the `kumiq` marketplace. If your `~/.claude/settings.json` lists the internal marketplace under `extraKnownMarketplaces`, delete its `kumiq` entry first. Otherwise adding this marketplace fails because its source doesn't match that entry. Then run:

```text
/plugin uninstall kumiq@kumiq
/plugin marketplace remove kumiq
```

In a Claude Code session, add this marketplace and install the plugin:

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

Start working as usual. The KumiQ server's guidance tells Claude to call `get_standards` for a task. You can also ask for it directly, for example:

```text
Get the KumiQ standards for this bug fix before you start.
```

## Update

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
- **Review metrics only.** The only usage data is the result of each finished code review, sent with the `report_review` tool. [PRIVACY.md](PRIVACY.md) describes exactly what it sends. The plugin itself collects no other usage data.
- **Claude Code only.** Other AI coding agents aren't supported yet.

## Troubleshooting

| Problem | What to do |
| :- | :- |
| `plugin:kumiq:kumiq` shows as needing authentication in `/mcp` | Your sign-in is missing or expired. Sign in again from `/mcp`. If it still needs authentication right after sign-in succeeds, see the next row. |
| Sign-in succeeds, but the server immediately needs authentication again | Your KumiQ account isn't linked to a company yet, so KumiQ refuses the connection. Signing in again won't help. [Contact KumiQ](https://www.kumiq.app/contact) to have your account linked. |
| Sign-in fails with a port or redirect error | Free port 19271 (see [Sign in](#sign-in)), then try again. |
| Tools fail with 401 | Your sign-in is no longer valid. Sign in again from `/mcp`. |
| The `plugin:kumiq:kumiq` server can't connect | Check your network connection to `https://mcp.kumiq.app`. Run `/mcp` to see the server's status. |
| Tool names conflict or appear twice | Uninstall KumiQ's internal `kumiq` plugin. See [Install](#install). |
| No KumiQ tools, and the session uses a claude.ai KumiQ connector (for example `claude.ai KumiQ`, needing authentication) instead of `plugin:kumiq:kumiq` | KumiQ is also added as a connector in claude.ai and the connector isn't signed in. Claude Code can then use the connector instead of the plugin's server, even when `claude mcp list` shows `plugin:kumiq:kumiq` as connected. Sign in to the connector in claude.ai, or remove it, then restart Claude Code. If the plugin's server is turned off in `/plugin`, turn it back on too. |

## Testing against stage

For KumiQ team members only. The published plugin always connects to production (`https://mcp.kumiq.app/mcp`). To try a change on KumiQ's stage environment first, load a local copy of the plugin that points at stage. Nothing in this repository changes, and you commit nothing.

1. Copy the plugin folder out of a clone of this repository:

   ```bash
   cp -R plugins/kumiq /tmp/kumiq-stage
   ```

2. In `/tmp/kumiq-stage/.mcp.json`, set the stage URL and the stage Claude Code client ID. Keep `callbackPort` at 19271. The client ID is public, not a secret.

   ```json
   {
     "mcpServers": {
       "kumiq": {
         "type": "http",
         "url": "https://stage-mcp.kumiq.app/mcp",
         "oauth": {
           "clientId": "40ds94r5h11voj8ljl6vgri7eg",
           "callbackPort": 19271
         }
       }
     }
   }
   ```

3. Optional: in `/tmp/kumiq-stage/.claude-plugin/plugin.json`, change `"name"` to `"kumiq-stage"`. The server then shows in `/mcp` as `plugin:kumiq-stage:kumiq`, so you can tell it apart from the installed production plugin.
4. Start Claude Code with the copy:

   ```bash
   claude --plugin-dir /tmp/kumiq-stage
   ```

5. Run `/mcp`, select the stage server and sign in with your stage KumiQ account. Port 19271 must be free, as for [Sign in](#sign-in). If your browser is already signed in to stage, sign-in reuses that user without asking, and signing out of KumiQ doesn't end that browser session. To sign in as a different user, first delete the browser's cookies for `kumiq-stage.auth.eu-central-1.amazoncognito.com`, or use a browser profile or private window with no stage session.

If the production plugin is also installed, its server loads in the same session with the same tools, and Claude can call either one. Disable it before the test with `claude plugin disable kumiq@kumiq`, and turn it back on afterwards with `claude plugin enable kumiq@kumiq`. To stop testing, start Claude Code without `--plugin-dir` and delete `/tmp/kumiq-stage`.

## Feedback

This is an alpha, and we want to hear what works and what doesn't. [Open an issue](https://github.com/KumiQ/KumiQ-Plugin/issues) for bugs, confusing steps or ideas. Issues are public, so don't include your company's standards, code or anything confidential. Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## Privacy and security

- [PRIVACY.md](PRIVACY.md) explains what the plugin sends and where.
- [SECURITY.md](SECURITY.md) explains how to report a vulnerability.

This repository contains configuration and documentation only. KumiQ's standards and the server's logic stay on KumiQ's servers.

## License

The plugin is licensed under the [KumiQ Proprietary License](LICENSE). Installing and using it needs a KumiQ account that KumiQ has granted access to, on a paid subscription or a free trial, alpha, beta or pilot program, or another written agreement with KumiQ. Versions 0.1.0 to 0.1.2 were released under the MIT License.
