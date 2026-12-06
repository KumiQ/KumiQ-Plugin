# Privacy

This page describes what the KumiQ plugin for Claude Code (version 0.1.7, alpha) sends, and where it sends it. KumiQ's [privacy policy](https://www.kumiq.app/privacy) covers how KumiQ handles that data.

## What the plugin sends

**Sign-in.** When you sign in, Claude Code runs a standard OAuth sign-in with KumiQ's identity provider (Amazon Cognito) in your browser. Claude Code stores the resulting tokens on your machine, in your system keychain (macOS) or its credentials file. It sends the access token to KumiQ with each tool call.

**Tool calls.** When Claude calls a KumiQ tool, Claude Code sends the call to `https://mcp.kumiq.app`. The arguments are task types (such as `bug-fix` or `docs`), standard IDs, workflow skill IDs, workflow stages, revisions, company IDs and repository names (as `owner/name`, such as `example-org/example-repo`). KumiQ uses your sign-in to find your company and returns that company's standards and workflow skills.

**Network details.** Like any HTTPS request, these calls also reach KumiQ with your IP address and Claude Code's standard request headers.

## What the plugin doesn't send

- The plugin doesn't read your files, and it doesn't send your source code, prompts or conversation to KumiQ. The tools are designed to receive only the short values listed above. Claude chooses those values, so avoid asking it to put code or other sensitive text into KumiQ tool calls.
- The session-start hook only prints a fixed reminder on your machine. It makes no network requests.
- The plugin collects no usage metrics.

## Changes

A later version will add hooks that report usage events to KumiQ. This page will be updated to describe exactly what they send before that version is released. [CHANGELOG.md](CHANGELOG.md) lists each version's changes.

## Contact

For privacy questions, contact KumiQ through [kumiq.app](https://www.kumiq.app).
