+++
title = "Backstage Tech Insights #9: MCP Actions Plugin"
slug = "backstage-tech-insights-mcp-actions-plugin"
description = "Query and interact with Backstage Tech Insights data through any AI assistant using the Model Context Protocol."
author = "Suraj Narwade"
date = "2026-12-21"
category = "Blog"
tags = ["backstage", "tech-insights", "mcp", "ai-agents", "platform-engineering"]
series = ["Backstage Tech Insights"]
+++

> **Update:** Tech Insights MCP actions are now built into the official backend plugin. For new setups, use the approach in [post #10](/blog/backstage-tech-insights-built-in-mcp-support/) instead of this standalone plugin.

Throughout this series, we have built a comprehensive compliance system with Tech Insights. Fact retrievers collect data, checks evaluate standards, and scorecards make problems visible to your teams. But visibility alone does not scale. What if your compliance data could talk to AI assistants? What if you could ask Claude, Codex, or any other AI tool about your platform and get answers backed by real data?

I built the Tech Insights MCP Actions plugin to do exactly that. It bridges Backstage Tech Insights with any AI assistant through the Model Context Protocol (MCP), exposing your compliance data as queryable actions.

---

## Why this matters

Your Tech Insights setup is now a source of truth about platform compliance. But that truth is scattered across dashboards, APIs, and database queries. When someone asks "which services are failing compliance checks?", they have to manually check dashboards or ask you to run a report.

With MCP actions, AI assistants can query Tech Insights directly. They see your data, understand your standards, and can suggest fixes based on what they find.

---

## What the plugin exposes

The plugin provides eight MCP actions that cover the full breadth of Tech Insights:

**Check management**
- List all available checks in your system
- Run checks for specific entities and see pass/fail results

**Entity reporting**
- Get comprehensive insights for an entity (all checks, facts, reasoning)
- Get a concise scorecard summary showing check statuses
- Get maturity ranking (Stone, Bronze, Silver, Gold)

**Fact tracking**
- Retrieve the latest facts collected for an entity
- Query historical facts within date ranges

**Schema inspection**
- List all available fact schemas, to understand what facts each retriever produces

---

## Installation

Install the package in your Backstage backend:

```bash
yarn --cwd packages/backend add @surajnarwade/plugin-tech-insights-mcp-actions-backend
```

Register it in your backend (`packages/backend/src/index.ts`):

```typescript
// packages/backend/src/index.ts
backend.add(import('@surajnarwade/plugin-tech-insights-mcp-actions-backend'));
```

Configure it in your Backstage `app-config.yaml`:

```yaml
backend:
  actions:
    pluginSources:
      - 'catalog'
      - 'tech-insights-mcp-actions'
```

Restart your backend and the plugin is active.

Backstage requires authentication on every request by default, so your MCP client must send a valid token. See the [authentication section of post #10](/blog/backstage-tech-insights-built-in-mcp-support/#authentication) for static token and OAuth options. The endpoint path in this post's examples is also illustrative; use the URL your MCP Actions Backend exposes.

---

## Using it with any AI tool

This plugin works with any AI platform that supports MCP:

**Claude Code**

```bash
claude mcp add --transport http tech-insights \
  http://localhost:7007/api/mcp-actions/v1 \
  --header "Authorization: Bearer $MCP_TOKEN"
```

**Other MCP-compatible tools (Cursor, VS Code, Codex)**

Any tool that supports HTTP MCP servers can be pointed at your Backstage instance. Most take a URL and headers in their MCP settings, for example:

```json
{
  "mcpServers": {
    "tech-insights": {
      "url": "http://localhost:7007/api/mcp-actions/v1",
      "headers": {
        "Authorization": "Bearer <your-token>"
      }
    }
  }
}
```

The exact config key names vary by client, so check your tool's MCP documentation.

The interface is the same. Point it at your Backstage instance, and the tool can query Tech Insights.

---

## Examples: What you can ask

Once connected, ask questions like:

**Simple queries:**
- "What is the maturity status of production-service-1?"
- "Show me the scorecard for my-api"
- "What checks are available in Tech Insights?"

**Deeper analysis:**
- "Which services are below Bronze maturity?"
- "What checks is team-platform failing?"
- "List all services missing documentation configuration"

**Historical investigation:**
- "Did my-service have TechDocs configured last week?"
- "Show me fact changes for payment-api over the last month"

The AI assistant queries Tech Insights in real-time and gives you current, accurate answers.

---

## Beyond reporting: AI agents that fix things

This is where it gets interesting. Your AI tool does not just answer questions. It can also suggest and execute fixes.

Imagine this conversation:

```
You: "What's failing for payment-service?"

Claude: [queries Tech Insights]
"Your payment-service is failing three checks:
1. Missing owner assignment
2. No TechDocs configuration
3. Missing security scanning in CI"

You: "Can you fix the missing owner?"

Claude: "I can create a PR to add the owner to your catalog-info.yaml.
Which team should own this service?"

You: "team-payments"

Claude: [creates PR with owner assignment]
"PR #1234 created. Once merged, the check will pass."
```

The AI assistant can:

- Understand what is failing
- Ask clarifying questions
- Take action (create PRs, open issues, modify configurations)
- Track progress

---

## Custom tools for your organization

The catch is that fixes are not standardized. Every organization:

- Stores configurations differently
- Has different deployment systems
- Runs different CI/CD pipelines
- Has different approval processes

So the plugin does not come with pre-built "fix" actions. Instead, you write custom MCP tools specific to your organization.

A custom tool is something your AI assistant can call to make a change. The sketches below are pseudocode to show the idea, not a real registration API:

```typescript
// Pseudocode: tools your organization would add to its own MCP server

const addOwnerSkill = {
  name: "add_service_owner",
  description: "Add an owner to a service's catalog-info.yaml",
  inputSchema: {
    type: "object",
    properties: {
      entityName: { type: "string" },
      ownerTeam: { type: "string" }
    }
  },
  handler: async ({ entityName, ownerTeam }) => {
    // Your custom logic:
    // 1. Find the service repo
    // 2. Checkout a branch
    // 3. Update catalog-info.yaml
    // 4. Create a PR
  }
};

const enableTechDocsSkill = {
  name: "enable_techdocs",
  description: "Set up TechDocs configuration for a service",
  handler: async ({ entityName }) => {
    // Your custom logic:
    // 1. Create docs/ folder
    // 2. Add mkdocs.yml
    // 3. Create PR
  }
};
```

You write the tools that match your platform. Claude or your AI tool uses them to automate fixes based on what Tech Insights finds.

---

## Real scenarios

**Scenario 1: Compliance audit**

```
You: "Run a compliance check on all payment services"

AI: [queries Tech Insights for all payment services]
Reports back:
- 8 services at Silver maturity
- 3 services at Bronze (missing TechDocs)
- 1 service at Stone (no owner, no documentation)

You: "Fix the Stone service"

AI: [uses your org's custom tools]
Creates issues, PRs, and Slack notifications for each fix
```

**Scenario 2: Onboarding investigation**

```
You: "A new service was deployed. Is it compliant?"

AI: [runs checks on the new service]
Reports what is missing and suggests fixes
Creates PRs automatically for common fixes
```

**Scenario 3: Incident investigation**

```
You: "Was my-service compliant when the outage happened?"

AI: [queries historical facts]
Shows you the exact compliance state at that time
Identifies which standards were violated
```

---

## What the plugin can and cannot do

**It can:**
- Query your Tech Insights data in real-time
- Show what is failing and why
- Suggest fixes based on failures
- Execute fixes through custom tools you write
- Track compliance over time

**It does not:**
- Modify code or infrastructure itself. The plugin is read-only, and any change comes from tools you add
- Execute fixes without tools you define
- Expose anything beyond Tech Insights data

Whether a fix runs automatically or waits for your approval depends on your MCP client's confirmation settings and on how you build your custom tools. Keep a human review step, such as a PR, in the loop.

The AI tool has only the data and tools you give it.

---

## Getting started

1. Install the plugin (see installation section above)
2. Connect your favorite AI tool (Claude, Codex, or others) to your Backstage MCP endpoint
3. Ask it a question about your platform
4. Once you see it working, write one or two custom tools for common fixes in your org
5. Let the AI tool help you maintain compliance

Start small. Do not try to automate everything. Pick one failing check and one tool that fixes it. Iterate from there.

---

## References

- **GitHub Repository**: [tech-insights-mcp-actions-backend](https://github.com/surajnarwade/tech-insights-mcp-actions-backend)
- **npm Package**: [@surajnarwade/plugin-tech-insights-mcp-actions-backend](https://www.npmjs.com/package/@surajnarwade/plugin-tech-insights-mcp-actions-backend)
- **Model Context Protocol**: [MCP Documentation](https://modelcontextprotocol.io/)
- **Anthropic API**: [Claude API Documentation](https://docs.anthropic.com/)
- **Backstage Tech Insights**: [Community Plugin](https://github.com/backstage/community-plugins/tree/main/workspaces/tech-insights)

---

The goal of Tech Insights has always been to make compliance visible and measurable. With MCP actions, it becomes interactive. Your team can ask questions and get answers. AI tools can help find and fix problems. That is the bridge between knowing your standards and actually maintaining them.
