# Changelog

All notable changes to the KumiQ plugin are listed here. Versions follow [semantic versioning](https://semver.org).

## 0.1.10 (alpha)

- The READMEs describe domains. KumiQ now groups standards and workflows by domain (engineering, marketing, finance and HR) and returns only those of the domains assigned to your account. A company can have several workflows, each with a description of the work it is for. Marketing, finance and HR get a default workflow with an implementation stage, where your company adds its own skills, and a review stage, where KumiQ's new `work-reviewer` skill by default checks the finished work against the requirements and your company's standards and records the result with `report_review`, so the results appear in the KumiQ dashboard the same way code reviews do.
- The intro and the campaign example say that for marketing, finance and HR KumiQ provides two baseline standards (credentials and personal or confidential information) and your company adds its other standards and skills in the KumiQ dashboard.
- The READMEs and PRIVACY.md describe `report_review` as recording the result of a review, not only a code review.
- The troubleshooting table explains what to do when you get engineering standards for other work: the account isn't in that domain yet, and KumiQ adds it on request.
- PRIVACY.md now lists the optional workflow ID among the tool arguments and says KumiQ reads the account's domains from the sign-in.
- `list_company_standards` also shows only the standards of your domains (KumiQ server change).
- Requirements say KumiQ assigns domains and an account without one gets engineering; the intro and examples cover work beyond code; troubleshooting says a new domain takes effect when your sign-in next refreshes, without naming a fixed time.
- The READMEs and PRIVACY.md describe what the KumiQ server and its review skills do, instead of saying what they tell or ask Claude to do.
- The README inside the plugin is now plain text, without commands, code blocks or links. The install, update and sign-in steps are in the main README of this repository.
- Adds the marketing, finance and hr keywords. The plugin's behavior is unchanged.

## 0.1.9 (alpha)

- The READMEs and PRIVACY.md now describe `report_review`, the seventh KumiQ tool, which the KumiQ server added on 2026-12-06. At the end of a code review, your company's code-reviewer workflow skill asks Claude to call it once with the verdict, the number of findings in each group and the IDs and versions of the standards the review checked. It never receives code or finding text. PRIVACY.md describes what is stored, the 90-day retention and the daily limits, and no longer says the plugin collects no usage metrics.
- Corrects the advice about a claude.ai KumiQ connector added in v0.1.7. While the connector is added but not signed in, Claude Code can use it instead of the plugin's server, and no KumiQ tools appear. The READMEs now say to sign in to the connector or remove it.
- The plugin's behavior is unchanged.

## 0.1.8 (alpha)

- Removes the session-start reminder hook. Anthropic's plugin directory accepts command hooks only from verified organizations. The KumiQ server already gives Claude the same guidance when it connects: when standards cover a task, and when to retrieve them again. The plugin now contains only the KumiQ MCP server and runs nothing on your machine. The READMEs, PRIVACY.md and SECURITY.md are updated to match.

## 0.1.7 (alpha)

- The plugin and marketplace descriptions, both READMEs and the session-start reminder now say "standards" instead of "engineering standards". The READMEs add that KumiQ brings your organization's standards and workflows to every department, starting with engineering.
- The READMEs now say which to keep when KumiQ is also added as a claude.ai connector: keep the plugin. Claude Code uses the plugin's server and hides the connector, which has the same URL, so the connector doesn't need removing. The troubleshooting section no longer says the connector replaces the plugin's server: that happens only when the plugin's server is turned off.
- The README's install steps now say to delete the internal marketplace's `extraKnownMarketplaces` entry from `~/.claude/settings.json`, which otherwise makes adding this marketplace fail.
- The plugin author and marketplace owner are now "KumiQ ApS", the copyright holder named in the LICENSE.
- The reminder's wording changes as above; otherwise the plugin's behavior is unchanged.

## 0.1.6 (alpha)

- The READMEs now describe all six KumiQ tools. `list_standard_companies` and `list_company_standards` show your company and its current standards: company users see only their own company, and KumiQ staff can choose any company. The plugin-folder README described them as staff-only, and the main README didn't list them. PRIVACY.md now lists company IDs and repository names among the tool arguments. The plugin's behavior is unchanged.

## 0.1.5 (alpha)

- Updates the KumiQ Proprietary License. Installing and using the plugin now needs a KumiQ account that KumiQ has granted access to, on a paid subscription or a free trial, alpha, beta or pilot program, or another written agreement with KumiQ, under the terms KumiQ provides for it. The license also lets Anthropic install, run and test the plugin to review its directory listing. The description and READMEs now say this instead of requiring a paid subscription. The plugin's behavior is unchanged.

## 0.1.4 (alpha)

- The plugin's description now says that it needs an active paid KumiQ subscription or another written agreement with KumiQ, as its license requires. The plugin's behavior is unchanged.

## 0.1.3 (alpha)

- Changes the license from MIT to the KumiQ Proprietary License (see [LICENSE](LICENSE)). Installing and using the plugin now needs an active paid KumiQ subscription or another written agreement with KumiQ. A copy of the license is now in the plugin folder, so it is installed with the plugin. Versions 0.1.0 to 0.1.2 remain available under the MIT License. The plugin's behavior is unchanged.

## 0.1.2 (alpha)

- Rewords the session-start reminder as facts instead of instructions, the same way the KumiQ server's guidance was reworded (KUM-83). It says when a task is covered by your company's standards, what a second call does when `unresolved_context` has entries, when standards are retrieved again, and that an unavailable or signed-out server is reported to the user. It is still advice only and blocks nothing.

## 0.1.1 (alpha)

- Rewords the session-start reminder. It now says what KumiQ provides and when to call `get_standards`, without telling Claude to follow the guidance the server returns. It still asks Claude to call `get_standards` once more with known task types when `unresolved_context` in the result has entries. This prepares the plugin for Anthropic's directory. It is still advice only and blocks nothing.

## 0.1.0 (alpha)

First public alpha.

- Connects Claude Code to the KumiQ MCP server at `https://mcp.kumiq.app/mcp`, with sign-in through Claude Code's built-in OAuth.
- Adds the KumiQ tools: `get_standards`, `get_standard`, `list_workflow_skills` and `get_workflow_skill`.
- Adds a session-start reminder to retrieve KumiQ standards before changing files. It is advice only and blocks nothing.
- No edit enforcement and no usage metrics yet.
