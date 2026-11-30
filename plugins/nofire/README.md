# NOFire AI plugin for Claude Code

[NOFire AI](https://nofire.ai) runs safe autonomous operations for production: every action starts from the right production context, then your runbooks, then your policy, then the record. This plugin brings that production context into Claude Code. Ask what NOFire AI found in an investigation, what changed in a service, how risky a deploy is, or build an agent for production work, without leaving your editor.

The plugin connects Claude Code to the NOFire AI MCP server (`https://mcp.nofire.ai/mcp`) and adds three skills.

## Install

```
/plugin marketplace add NOFireAI/claude-code-plugin
/plugin install nofire@nofire
```

Then run `/mcp`, pick `nofire`, and choose **Authenticate**. Your browser opens my.nofire.ai, you sign in, and Claude Code is connected. There is no API key to create or paste.

You need a NOFire AI account with connected infrastructure. See the [quickstart](https://docs.nofire.ai/quickstart).

### Without the plugin

```
claude mcp add --transport http nofire https://mcp.nofire.ai/mcp
```

Then run `/mcp` and authenticate the same way. You get the tools but not the skills.

## Skills

| Skill | What it does |
|---|---|
| `/nofire:read-investigation` | Read what NOFire AI found in an incident: the root cause, its confidence, and whether a person confirmed it. |
| `/nofire:check-deploy-risk` | Score a deploy or merge, show the blast radius and recent incidents. |
| `/nofire:build-agent` | Build or edit an Agent Studio agent, its workflows and skills, then test it. |

You can also just ask, for example "why did checkout-api page last night?" or "is it safe to deploy checkout-api?" and Claude picks the skill.

## Tools

The MCP server offers tools for the entity graph (`nofire_search_entities`, `nofire_get_entity_dependencies`, `nofire_get_entity_changes`, `nofire_get_entity_metrics`), risk (`nofire_assess_deployment_risk`, `nofire_analyze_blast_radius`), incidents (`nofire_find_related_incidents`, `nofire_get_cluster_summary`, `nofire_get_recent_deploys`), knowledge (`nofire_search_knowledge`) and Agent Studio (`nofire_list_agents`, `nofire_create_agent`, and more). What you can see and change follows your role in NOFire AI.

## Troubleshooting

- **Not signed in:** run `/mcp`, select `nofire`, choose Authenticate.
- **Signed out after a while:** sign in again the same way.
- **Update the plugin:** `/plugin marketplace update nofire`.

## Data and network

- The plugin ships configuration and skill text only. It has no scripts, hooks, executables or dependencies, and it runs nothing on your machine.
- The only network destination it declares is the NOFire AI MCP server, `https://mcp.nofire.ai/mcp`. Sign-in happens in your browser on `https://my.nofire.ai` with OAuth. The plugin never sees or stores your password, and no API key is written to disk by the plugin.
- When you ask a question, your client sends the matching tool call to NOFire AI and gets the result back. What you can read or change follows your role in NOFire AI. The skills that save something (`/nofire:build-agent`) tell you what they will save and wait for your yes first.
- The plugin does not store data itself. Tool results are part of your conversation, so they are handled by your client and your model provider under your own plan and settings. NOFire AI handles your account data under its [privacy policy](https://nofire.ai/policy).
- The plugin is not meant for people under 18.

## Support

[docs.nofire.ai/mcp/getting-started](https://docs.nofire.ai/mcp/getting-started) or support@nofire.ai.

## License

Apache-2.0. See [LICENSE](LICENSE).
