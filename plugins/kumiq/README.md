# KumiQ

> **Alpha.** This plugin is in early testing. It needs a KumiQ account, and its behavior may change between versions.

[KumiQ](https://www.kumiq.app) keeps your company's standards and workflows in one place. This plugin connects Claude Code to KumiQ, so Claude can look up the standards and workflows that apply to a task before it starts: changing code, writing a campaign brief, preparing a budget or drafting a people policy.

KumiQ provides engineering standards. For marketing, finance and HR, KumiQ provides two baseline standards (keeping credentials out of shared work, and sharing personal or confidential information only with its intended audience), the task types and a default workflow with a review stage; your company adds its other standards and skills in the KumiQ dashboard.

KumiQ brings your organization's standards and workflows to every department, starting with engineering.

## What it provides

- **The KumiQ MCP server** at `https://mcp.kumiq.app/mcp`, with these tools:
  - `get_standards`: the standards that apply to the kind of work, such as a bug fix, a config change or docs, plus the workflows that apply to you and guidance on which one to follow.
  - `get_standard`: one standard in full.
  - `list_workflow_skills` and `get_workflow_skill`: your company's workflow skills for each stage of the work. Engineering workflows have specification, planning, implementation and review stages. Marketing, finance and HR get a default workflow with two stages: implementation, which has no KumiQ skills, so your company adds its own; and review, where KumiQ's `work-reviewer` skill by default checks the finished work against the requirements and your company's standards. When several workflows apply, Claude picks the one whose description fits the task.
  - `list_standard_companies` and `list_company_standards`: your company and its current standards, read-only. Company users see only their own company and the standards of their domains; KumiQ staff can choose any company.
  - `report_review`: records the result of a finished review in your company's KumiQ metrics: the verdict, the number of findings in each group and the standards the review checked. It's the only tool that writes data, and it never receives code, the reviewed work or finding text. The review skill (`code-reviewer` for engineering, `work-reviewer` by default for marketing, finance and HR) asks Claude to call it once at the end of a review, so every domain's review results appear in the KumiQ dashboard the same way.
- **Guidance from the KumiQ server** that tells Claude when to retrieve your company's standards. It's advice only and blocks nothing.

Standards and workflows cover only the domains (engineering, marketing, finance, HR) KumiQ assigned to your account.

## Requirements

- Claude Code.
- A KumiQ account that belongs to a company. KumiQ assigns domains (engineering, marketing, finance or HR); an account without one gets engineering. No account yet? [Request access](https://www.kumiq.app/contact) and mention the Claude Code plugin.
- Access that KumiQ has granted to that account, on a paid subscription or a free trial, alpha, beta or pilot program, or under another written agreement with KumiQ, and use under the terms KumiQ provides for it. The plugin's license requires it to install and use the plugin.

## Install

In Claude Code 2.1.275 or later, run:

```text
/plugin install kumiq --marketplace KumiQ/KumiQ-Plugin
```

Then run `/reload-plugins`, or start a new session. If you use KumiQ's internal plugin, remove it first: both use the name `kumiq`. If KumiQ is also added as a connector in claude.ai, sign in to the connector too, or remove it: while it isn't signed in, Claude Code can use it instead of the plugin's server, and no KumiQ tools appear. The [full README](https://github.com/KumiQ/KumiQ-Plugin#install) has the steps and the install for older versions.

## Sign in

The plugin uses Claude Code's built-in OAuth sign-in, so you don't need an API key. Run `/mcp`, select `plugin:kumiq:kumiq` and choose to authenticate, then sign in to KumiQ in your browser. Port 19271 must be free while you sign in.

## Privacy and security

The plugin doesn't read your files and doesn't send your code, prompts or conversation to KumiQ. Tool calls send only short values such as task types and skill IDs. At the end of a review, `report_review` sends the verdict, the finding counts and the IDs and versions of the standards checked, never code or finding text. The plugin runs no hooks or scripts on your machine and collects no other usage data. See [PRIVACY.md](https://github.com/KumiQ/KumiQ-Plugin/blob/main/PRIVACY.md) and [SECURITY.md](https://github.com/KumiQ/KumiQ-Plugin/blob/main/SECURITY.md).

## More

Installation, updates, troubleshooting and alpha limitations are in the [full README](https://github.com/KumiQ/KumiQ-Plugin#readme). The plugin is licensed under the KumiQ Proprietary License, in the `LICENSE` file installed with it ([latest version on GitHub](https://github.com/KumiQ/KumiQ-Plugin/blob/main/LICENSE)): installing and using it needs a KumiQ account that KumiQ has granted access to, on a paid subscription or a free trial, alpha, beta or pilot program, or another written agreement with KumiQ.
