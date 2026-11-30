# Security

## Report a vulnerability

Please report security issues privately. Don't open a public issue.

On GitHub, open this repository's **Security** tab and choose **Report a vulnerability**. Describe the issue, the steps to reproduce it, and the impact you expect. KumiQ will acknowledge your report and keep you updated while we fix it.

This covers the plugin in this repository and the KumiQ MCP server it connects to (`https://mcp.kumiq.app`).

## What this repository contains

This repository contains configuration and documentation only: a plugin manifest, the MCP server's address and public OAuth client ID, and a hook that prints a fixed reminder. It contains no executable code and no secrets. The OAuth client ID is public by design: the client has no secret, and sign-in uses PKCE.

Your sign-in tokens are stored by Claude Code on your machine, never in this repository.
