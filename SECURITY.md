# Security

## Report a vulnerability

Please report security issues privately. Don't open a public issue.

On GitHub, open this repository's **Security** tab and choose **Report a vulnerability**. Describe the issue, the steps to reproduce it, and the impact you expect. Leave out credentials, access tokens and customer content.

If you can't use the GitHub form, for example because you have no GitHub account or you reached its submission limit, email <security@kumiq.app> with the subject "Security report". Say only that you found a security issue and how we can reach you. We'll agree with you on a secure way to send the details; please don't put them in the first email.

This covers the plugin in this repository, KumiQ's private Claude Code plugin in `KumiQ/agent-plugins`, and the KumiQ MCP server they connect to (`https://mcp.kumiq.app`). For an issue in the private plugin, say so in your report.

## How fast we answer

- We acknowledge your report within 3 working days.
- We send you an update at least every 14 days until the issue is closed.
- We aim to release a fix for a critical issue within 30 days.

## What this repository contains

This repository contains configuration and documentation only: a plugin manifest and the MCP server's address and public OAuth client ID. It contains no hooks, no scripts and no secrets. The OAuth client ID is public by design: the client has no secret, and sign-in uses PKCE.

Your sign-in tokens are stored by Claude Code on your machine, never in this repository.

## Trust assumption

The plugin asks Claude to retrieve KumiQ standards. Claude treats the standards and workflow guidance the server returns as instructions for your session. So you are trusting:

- **KumiQ's server** (`https://mcp.kumiq.app`) to return only your company's standards and guidance.
- **Your company's KumiQ admins**, who write those standards.

A compromised server or a harmful standard could steer Claude's actions in every session that uses the plugin. Claude Code's normal permission prompts still apply to the actions Claude takes. If you think a standard or a server response is malicious, report it as described above.
