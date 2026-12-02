# Changelog

All notable changes to the KumiQ plugin are listed here. Versions follow [semantic versioning](https://semver.org).

## 0.1.0 (alpha)

First public alpha.

- Connects Claude Code to the KumiQ MCP server at `https://mcp.kumiq.app/mcp`, with sign-in through Claude Code's built-in OAuth.
- Adds the KumiQ tools: `get_standards`, `get_standard`, `list_workflow_skills` and `get_workflow_skill`.
- Adds a session-start reminder to retrieve KumiQ standards before changing files. It is advice only and blocks nothing.
- No edit enforcement and no usage metrics yet.
