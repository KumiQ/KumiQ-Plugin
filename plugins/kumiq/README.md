# KumiQ

**Alpha.** This plugin is in early testing. It needs a KumiQ account, and its behavior may change between versions.

KumiQ keeps your company's standards and workflows in one place. This plugin connects Claude Code to KumiQ, so Claude can look up the standards and workflows that apply to a task before it starts: changing code, writing a campaign brief, preparing a budget or drafting a people policy.

KumiQ provides engineering standards. For marketing, finance and HR, KumiQ provides two baseline standards (keeping credentials out of shared work, and sharing personal or confidential information only with its intended audience), the task types and a default workflow with a review stage; your company adds its other standards and skills in the KumiQ dashboard.

## What it provides

The plugin connects to one MCP server, run by KumiQ. It offers these tools:

- **get_standards** returns the standards that apply to the kind of work, such as a bug fix, a config change or docs, plus the workflows that apply to you and what each one is for.
- **get_standard** returns one standard in full.
- **list_workflow_skills** and **get_workflow_skill** return your company's workflow skills for each stage of the work. Engineering workflows have specification, planning, implementation and review stages. Marketing, finance and HR get a default workflow with two stages: implementation, which has no KumiQ skills, so your company adds its own; and review, where KumiQ's work-reviewer skill by default checks the finished work against the requirements and your company's standards. When several workflows apply, each has a description of the work it is for.
- **list_standard_companies** and **list_company_standards** show your company and its current standards, read-only. Company users see only their own company and the standards of their domains; KumiQ staff can choose any company.
- **report_review** records the result of a finished review in your company's KumiQ metrics: the verdict, the number of findings in each group and the standards the review checked. It's the only tool that writes data, and it never receives code, the reviewed work or finding text. KumiQ's review skills (code-reviewer for engineering, work-reviewer by default for marketing, finance and HR) end with this step, once per review, so every domain's review results appear in the KumiQ dashboard the same way.

The server also provides guidance that explains when a task is covered by your company's standards. It's advice only and blocks nothing.

Standards and workflows cover only the domains (engineering, marketing, finance, HR) KumiQ assigned to your account.

## Requirements

- Claude Code.
- A KumiQ account that belongs to a company. KumiQ assigns domains (engineering, marketing, finance or HR); an account without one gets engineering. If you also do engineering work, ask for both domains: once an account has a domain, it no longer gets engineering by default. No account yet? Request access on the contact page of the KumiQ website and mention the Claude Code plugin.
- Access that KumiQ has granted to that account, on a paid subscription or a free trial, alpha, beta or pilot program, or under another written agreement with KumiQ, and use under the terms KumiQ provides for it. The plugin's license requires it to install and use the plugin.

## Install and sign in

The main README in the KumiQ-Plugin repository on GitHub has the install, update and sign-in steps, and troubleshooting.

- If you use KumiQ's internal plugin, remove it first: both have the same name.
- If KumiQ is also added as a connector in your Claude account, sign in to the connector too, or remove it. While it isn't signed in, Claude Code can use it instead of the plugin's server, and no KumiQ tools appear.
- You sign in to KumiQ in your browser, from the MCP menu in Claude Code. You don't need an API key. Port 19271 must be free while you sign in.

## Privacy and security

The plugin doesn't read your files and doesn't send your code, prompts or conversation to KumiQ. Tool calls send only short values such as task types and skill IDs. At the end of a review, report_review sends the verdict, the finding counts and the IDs and versions of the standards checked, never code, the reviewed work or finding text. The plugin runs no hooks or scripts on your machine and collects no other usage data. The repository's privacy page and security policy have the details.

## License

The plugin is licensed under the KumiQ Proprietary License, in the license file installed with it. Installing and using it needs a KumiQ account that KumiQ has granted access to, on a paid subscription or a free trial, alpha, beta or pilot program, or another written agreement with KumiQ.
