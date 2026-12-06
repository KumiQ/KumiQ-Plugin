# KumiQ

> **Alpha.** This plugin is in early testing. It needs a KumiQ account, and its behavior may change between versions.

[KumiQ](https://www.kumiq.app) keeps your company's standards and workflows in one place. This plugin connects Claude Code to KumiQ, so Claude can look up the standards that apply to a task before it changes your code.

KumiQ brings your organization's standards and workflows to every department, starting with engineering.

## What it provides

- **The KumiQ MCP server** at `https://mcp.kumiq.app/mcp`, with these read-only tools:
  - `get_standards`: the standards that apply to the kind of work, such as a bug fix, a config change or docs, plus your company's workflow stages.
  - `get_standard`: one standard in full.
  - `list_workflow_skills` and `get_workflow_skill`: your company's workflow skills for each stage of the work.
  - `list_standard_companies` and `list_company_standards`: your company and its current standards, read-only. Company users see only their own company; KumiQ staff can choose any company.
- **A session-start reminder** for Claude to retrieve KumiQ standards before changing files. It's advice only and blocks nothing.

## Requirements

- Claude Code.
- A KumiQ account that belongs to a company. No account yet? [Request access](https://www.kumiq.app/contact) and mention the Claude Code plugin.
- Access that KumiQ has granted to that account, on a paid subscription or a free trial, alpha, beta or pilot program, or under another written agreement with KumiQ, and use under the terms KumiQ provides for it. The plugin's license requires it to install and use the plugin.

## Install

In Claude Code 2.1.275 or later, run:

```text
/plugin install kumiq --marketplace KumiQ/KumiQ-Plugin
```

Then run `/reload-plugins`, or start a new session. If you use KumiQ's internal plugin, remove it first: both use the name `kumiq`. If KumiQ is also added as a connector in claude.ai, keep the plugin and remove the connector (claude.ai **Settings → Connectors**; ask your claude.ai admin if your organization added it), because Claude Code otherwise uses the connector instead of the plugin's server. The [full README](https://github.com/KumiQ/KumiQ-Plugin#install) has the steps and the install for older versions.

## Sign in

The plugin uses Claude Code's built-in OAuth sign-in, so you don't need an API key. Run `/mcp`, select `plugin:kumiq:kumiq` and choose to authenticate, then sign in to KumiQ in your browser. Port 19271 must be free while you sign in.

## Privacy and security

The plugin doesn't read your files and doesn't send your code, prompts or conversation to KumiQ. Tool calls send only short values such as task types and skill IDs. The session-start reminder makes no network requests, and the plugin collects no usage metrics. See [PRIVACY.md](https://github.com/KumiQ/KumiQ-Plugin/blob/main/PRIVACY.md) and [SECURITY.md](https://github.com/KumiQ/KumiQ-Plugin/blob/main/SECURITY.md).

## More

Installation, updates, troubleshooting and alpha limitations are in the [full README](https://github.com/KumiQ/KumiQ-Plugin#readme). The plugin is licensed under the KumiQ Proprietary License, in the `LICENSE` file installed with it ([latest version on GitHub](https://github.com/KumiQ/KumiQ-Plugin/blob/main/LICENSE)): installing and using it needs a KumiQ account that KumiQ has granted access to, on a paid subscription or a free trial, alpha, beta or pilot program, or another written agreement with KumiQ.
