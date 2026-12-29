# Privacy

This page describes what the KumiQ plugin for Claude Code (version 0.1.11, alpha) sends, and where it sends it. KumiQ's [privacy policy](https://www.kumiq.app/privacy) covers how KumiQ handles that data.

## What the plugin sends

**Sign-in.** When you sign in, Claude Code runs a standard OAuth sign-in with KumiQ's identity provider (Amazon Cognito) in your browser. Claude Code stores the resulting tokens on your machine, in your system keychain (macOS) or its credentials file. It sends the access token to KumiQ with each tool call.

**Tool calls.** When Claude calls a KumiQ tool, Claude Code sends the call to `https://mcp.kumiq.app`. The arguments are task types (such as `bug-fix` or `docs`), standard IDs, workflow skill IDs, workflow IDs, workflow stages, revisions, company IDs and repository names (as `owner/name`, such as `example-org/example-repo`). KumiQ uses your sign-in to find your company and the domains (engineering, marketing, finance or HR) KumiQ assigned to your account, and returns that company's standards and workflow skills for those domains.

**Review results.** KumiQ's review skills (`code-reviewer` for engineering, `work-reviewer` by default for marketing, finance and HR) end by recording the result with `report_review`, once per review. That call sends:

- the verdict: `approve`, `request_changes` or `needs_human`;
- the number of findings in each group: must fix, should fix and nice to have;
- the ID and version of each KumiQ standard the review checked (up to 100).

It doesn't send code, file names or finding text. KumiQ keeps only standards that belong to your company, at their current version, and stores the report in your company's KumiQ metrics with the time and a pseudonymous ID. That ID is derived from your account and your company, isn't your account ID, and isn't shown in metrics reports. Reports are deleted after 90 days. KumiQ records up to 100 reports per person and 500 per company each UTC day, and refuses the rest. The review's verdict doesn't depend on whether it was recorded.

**Network details.** Like any HTTPS request, these calls also reach KumiQ with your IP address and Claude Code's standard request headers.

## What the plugin doesn't send

- The plugin doesn't read your files, and it doesn't send your source code, prompts or conversation to KumiQ. The tools are designed to receive only the short values listed above. Claude chooses those values, so avoid asking it to put code or other sensitive text into KumiQ tool calls.
- The plugin runs no hooks or scripts on your machine.
- Apart from the review results above, the plugin sends no usage metrics.

## Changes

A later version will add hooks that report usage events to KumiQ. This page will be updated to describe exactly what they send before that version is released. [CHANGELOG.md](CHANGELOG.md) lists each version's changes.

## Contact

For privacy questions, contact KumiQ through [kumiq.app](https://www.kumiq.app).
