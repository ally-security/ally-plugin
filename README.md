# Ally Plugin

This repository is published automatically from Ally's main codebase. Direct
changes here are replaced by the next publication.

Use Ally Security from Codex or Claude Code through MCP. The plugin provides
access to Ally organizations, tabletops, quests, scenario templates, audit
logs, and knowledge-base tools. It also includes dedicated skills and local
validators for credible Quest scenarios and reusable scenario-template drafts.

You need an [Ally Security](https://ally.security) account and either Codex or
Claude Code. Customer tools require a paid workspace or active trial. Each
workspace applies its own permissions. A free account can connect with no
customer tools available.

## Codex

Install the marketplace and plugin:

```bash
codex plugin marketplace add ally-security/ally-plugin
codex plugin add ally@ally-marketplace
```

Restart Codex, sign in to Ally when prompted, then try:

> Use Ally to list my organizations.

## Claude Code

Install the marketplace and plugin:

```bash
claude plugin marketplace add ally-security/ally-plugin
claude plugin install ally@ally-marketplace
```

Restart Claude Code, sign in to Ally when prompted, then try:

> Use Ally to list my organizations.

## Connection

Both clients connect to the hosted Ally MCP endpoint:

```text
https://api.app.ally.security/mcp
```

Authentication uses Ally's OAuth sign-in flow. No API key needs to be added to
this repository.

## Scenario authoring

- `$ally-quest-scenario` designs, reviews, and validates Quest scenario JSON.
- `$ally-scenario-template` builds canonical schema-v2 documents and safely
  creates or edits unpublished drafts through ETag-protected MCP tools.

The validators run with Node.js and do not contact production. See each skill's
`scripts/` directory for command usage.

## Quest drafts and edits

Ally supports creating unpublished Quests and editing Quest titles
and selected scenarios in Codex and Claude Code. Your connected Ally server
must advertise the Quest write schemas. See the
[Quest write guide](plugins/ally/skills/ally/references/quest-writes.md) for
required permissions, revisions, and supported attachments.

For an existing Codex installation, refresh the marketplace and install the
current version:

```bash
codex plugin marketplace upgrade ally-marketplace
codex plugin add ally@ally-marketplace
```

For an existing Claude Code installation, refresh the marketplace and plugin:

```bash
claude plugin marketplace update ally-marketplace
claude plugin update ally@ally-marketplace
```

Start a new session after upgrading to refresh the tool schemas.
