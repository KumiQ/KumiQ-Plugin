# Security

## Report a vulnerability

Please report security issues privately. Don't open a public issue.

On GitHub, open this repository's **Security** tab and choose **Report a vulnerability**. Describe the issue, the steps to reproduce it, and the impact you expect. KumiQ will acknowledge your report and keep you updated while we fix it.

This covers the plugin in this repository and the KumiQ MCP server it connects to (`https://mcp.kumiq.app`).

## What this repository contains

This repository contains configuration and documentation only: a plugin manifest, the MCP server's address and public OAuth client ID, and a hook that runs one `echo` command to print a fixed reminder. It contains no scripts and no secrets. The OAuth client ID is public by design: the client has no secret, and sign-in uses PKCE.

Your sign-in tokens are stored by Claude Code on your machine, never in this repository.

## Trust assumption

The plugin asks Claude to retrieve KumiQ standards and to follow the workflow guidance the server returns. Claude treats that content as instructions for your session. So you are trusting:

- **KumiQ's server** (`https://mcp.kumiq.app`) to return only your company's standards and guidance.
- **Your company's KumiQ admins**, who write those standards.

A compromised server or a harmful standard could steer Claude's actions in every session that uses the plugin. Claude Code's normal permission prompts still apply to the actions Claude takes. If you think a standard or a server response is malicious, report it as described above.
