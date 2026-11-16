# ai-plugins

The Niice plugins for AI clients. A plugin gives an AI client two things in
one install: the Niice connector (an MCP server) and the skills that tell
the model when to use it.

## Install

In Claude Code:

```
/plugin install niice --marketplace niice/ai-plugins
```

In the Claude app, add `niice/ai-plugins` as a marketplace in Customize >
Plugins, and install "niice" from it. Then connect the Niice connector on
the plugin's Connectors tab and sign in.

The repository is private, so you need access to it on GitHub.

## Why a plugin, and not only the connector

The connector has instructions for the model, but the Claude app did not
give them to the model in our test (NIICE-1713). The model then had the
Niice tools and no rule that told it when to use them. A skill description
does reach the model. So the skills carry the rules.

## Layout

```
.claude-plugin/marketplace.json   this repository as a Claude marketplace
plugins/niice/
  .claude-plugin/plugin.json      the Claude manifest
  .mcp.json                       the Niice connector
  skills/
    niice-brand-lookup/           look up the brand before creative work
    niice-review-submit/          offer to send a new asset for review
```

`plugin.json` has no `version`. Claude then uses the commit as the version,
so each push is an update. Add a `version` when a release must stay fixed.

## Skills

Write a skill for every AI client, not only for Claude. Skills and MCP
servers work in other clients too, and only the manifest differs. Do not
name a client in a skill, and do not use a feature that only one client has.

## Not done yet

- **Other clients.** OpenAI Codex reads a `.codex-plugin/plugin.json`
  manifest. It is not here, because we did not verify its fields.
- **The connector URL.** `.mcp.json` points at `https://niice.co/mcp`, one
  URL for every account. The server finds the account from the token of
  the user, not from the host, and the sign-in is the normal Niice sign-in
  page. We did not test it with a user who must sign in through SSO.
- **The review feed** is on for a few accounts only. In an account with the
  feed off, `niice-review-submit` tells the person that the feed is not
  available.
