+++
title = "Backstage Tech Insights #10: Built-in MCP Support"
slug = "backstage-tech-insights-built-in-mcp-support"
description = "Tech Insights now ships MCP actions in the official backend plugin. Here is how to set it up and query your compliance data from any AI assistant."
author = "Suraj Narwade"
date = "2026-12-22"
category = "Blog"
tags = ["backstage", "tech-insights", "mcp", "ai-agents", "platform-engineering"]
series = ["Backstage Tech Insights"]
+++

In [post #9](/blog/backstage-tech-insights-mcp-actions-plugin/), I shared a standalone plugin I wrote that exposed Tech Insights data over MCP. It worked, but it was a separate package you had to install and keep up to date.

So I took the idea upstream. [PR #11416](https://github.com/backstage/community-plugins/pull/11416) got merged into `backstage/community-plugins`, and now the official `@backstage-community/plugin-tech-insights-backend` registers MCP actions out of the box. No extra plugin needed.

This post covers how to turn it on and what you get.

---

## How it works

Backstage has an Actions Registry. Plugins register actions there, and the MCP Actions Backend (`@backstage/plugin-mcp-actions-backend`) exposes those actions as MCP tools.

The Tech Insights backend now registers its own actions. You don't write any glue code. You only tell the MCP backend to pick them up.

---

## Setup

If you don't have the MCP Actions Backend yet, add it:

```bash
yarn --cwd packages/backend add @backstage/plugin-mcp-actions-backend
```

```typescript
// packages/backend/src/index.ts
backend.add(import('@backstage/plugin-mcp-actions-backend'));
```

Make sure your Tech Insights backend is on a version that includes the actions (3.4.0 or newer), then update `app-config.yaml`:

```yaml
backend:
  actions:
    pluginSources:
      - catalog
      - tech-insights
      - auth

mcpActions:
  servers:
    tech-insights:
      name: Tech Insights
      description: Query Tech Insights facts, checks, scorecards, and maturity.
      filter:
        include:
          - id: 'tech-insights:*'
```

Two things are happening here. `pluginSources` tells Backstage which plugins' actions to load. You only strictly need `tech-insights`; `catalog` and `auth` are included here so you can add catalog and auth-related servers later, so drop them if you don't need them. The `servers` block creates a dedicated MCP server that only exposes Tech Insights actions, so your AI tool doesn't get flooded with every action in your portal.

Restart the backend. The server is now at:

```
http://localhost:7007/api/mcp-actions/v1/tech-insights
```

---

## The actions

Three actions are always registered. They only need the fact store:

- `get-tech-insights-fact-schemas`: the latest schemas for your configured fact retrievers
- `get-tech-insights-latest-facts`: the latest facts for an entity
- `get-tech-insights-facts-in-range`: facts for an entity over an ISO 8601 time range

Five more show up only when a FactChecker is configured (the setup from [post #4](/blog/setting-up-backstage-tech-insights-checks/)):

- `get-tech-insights-checks`: all configured checks
- `run-tech-insights-checks`: run selected checks against an entity
- `get-tech-insights-entity-insights`: an entity's applicable checks and their results
- `get-tech-insights-entity-scorecard`: a categorized compliance scorecard for an entity
- `get-tech-insights-entity-maturity`: an entity's maturity rank, based on ranked checks

All of them are read-only. They are marked as non-destructive and idempotent, so MCP clients can run them without nagging you for confirmation each time.

One note on names. The MCP backend prefixes tool names with the plugin ID by default, so your client may show them as `tech-insights.get-tech-insights-entity-maturity` (the action IDs used in the `filter` above use a colon, like `tech-insights:get-tech-insights-entity-maturity`; the client-facing separator can differ). If you want short names, set `mcpActions.namespacedToolNames: false`.

---

## Authentication

By default, Backstage requires auth on every request. You have two options.

**Static token.** Quick and good for trying things out locally. Keep the token in an environment variable or secret store, never in a committed file:

```yaml
backend:
  auth:
    externalAccess:
      - type: static
        options:
          token: ${MCP_TOKEN}
          subject: mcp-clients
        accessRestrictions:
          - plugin: mcp-actions
          - plugin: catalog
          - plugin: tech-insights
```

Your client then sends `Authorization: Bearer <token>`.

**OAuth with CIMD.** Better for real use, because each person signs in as themselves. It needs the new frontend system, `auth-backend`, and the `@backstage/plugin-auth` frontend plugin. Then enable it:

```yaml
auth:
  clientIdMetadataDocuments:
    enabled: true
```

When you add the server to Claude, Cursor or VS Code, a popup opens in Backstage asking you to approve access. No token to copy around.

---

## Permissions

This part matters. MCP requests use the same Tech Insights permissions as the REST API. The AI tool can only see what the signed-in identity can see.

So if you use the permission framework, the identity behind your MCP client needs the fact retriever and check permissions. If you get empty or denied results, check that first.

---

## Connecting a client

With Claude Code, it's one command:

```bash
claude mcp add --transport http tech-insights \
  http://localhost:7007/api/mcp-actions/v1/tech-insights \
  --header "Authorization: Bearer $MCP_TOKEN"
```

Other clients take the same URL in their MCP settings. The endpoint is plain HTTP MCP, so anything that supports it works.

---

## What you can ask

Once connected, try things like:

- "What is the maturity rank of component:default/payment-api?"
- "Which checks is my-service failing, and why?"
- "Show me the scorecard for component:default/my-service"
- "Did my-service have TechDocs configured two weeks ago?"
- "What fact schemas do we have?"

The assistant picks the right action, calls it, and explains the result. Entities are referenced by entity ref, like `component:default/my-service`, so it helps to use that format in your prompts.

---

## Moving from the standalone plugin

If you used the plugin from post #9:

1. Remove `@surajnarwade/plugin-tech-insights-mcp-actions-backend` from your backend.
2. Upgrade `@backstage-community/plugin-tech-insights-backend` to 3.4.0 or newer.
3. Add the config shown above.
4. Update any saved prompts or client configs that referenced the old action names.

The action IDs were renamed during review, so use the names in this post, not the early ones from the PR description.

---

## Where this goes next

Because the actions are read-only, this setup is safe to hand to a team, as long as the permissions above are set up the way you want. The fixing part is still up to you. Pair this server with your catalog and scaffolder MCP servers, and your assistant can find a failing check and open a PR to fix it, like we talked about in post #9.

Want more actions? The code is in the open. Check [PR #11416](https://github.com/backstage/community-plugins/pull/11416) for how they are built, and send a PR if something is missing.

---

## References

- [PR #11416: Add MCP actions](https://github.com/backstage/community-plugins/pull/11416)
- [Tech Insights backend plugin](https://github.com/backstage/community-plugins/tree/main/workspaces/tech-insights/plugins/tech-insights-backend)
- [Backstage MCP Actions Backend docs](https://backstage.io/docs/ai/mcp-actions/)
- [Model Context Protocol](https://modelcontextprotocol.io/)
