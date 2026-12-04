# Changelog

All notable changes to the KumiQ plugin are listed here. Versions follow [semantic versioning](https://semver.org).

## 0.1.1 (alpha)

- Rewords the session-start reminder. It now says what KumiQ provides and when to call `get_standards`, without telling Claude to follow the guidance the server returns. It still asks Claude to call `get_standards` once more with known task types when `unresolved_context` in the result has entries. This prepares the plugin for Anthropic's directory. It is still advice only and blocks nothing.

## 0.1.0 (alpha)

First public alpha.

- Connects Claude Code to the KumiQ MCP server at `https://mcp.kumiq.app/mcp`, with sign-in through Claude Code's built-in OAuth.
- Adds the KumiQ tools: `get_standards`, `get_standard`, `list_workflow_skills` and `get_workflow_skill`.
- Adds a session-start reminder to retrieve KumiQ standards before changing files. It is advice only and blocks nothing.
- No edit enforcement and no usage metrics yet.
