---
name: build-agent
description: Build or edit a NOFire AI Agent Studio agent (its workflows, skills and spec) from Claude Code. Use when the user asks to create, change or check a NOFire AI agent, workflow or skill.
---

# Build or edit an Agent Studio agent

Use the NOFire AI MCP tools. Do not guess the rules for agents: NOFire AI serves its own build guide.

1. Call `nofire_get_build_guide` with `kind` set to `agent` (or `workflow` for a workflow alone). Follow it step by step. It is the source of truth and changes with the product.
2. To edit an existing agent, read it first with `nofire_get_agent` (and `nofire_list_agents` to find its name). Start from its draft and keep its `expected_revision`.
3. Read what exists before you write: `nofire_list_workflows`, `nofire_get_workflow`, `nofire_list_skills`, `nofire_get_skill`, `nofire_list_tools`, `nofire_get_tool_schemas`. Reuse a workflow or skill that fits.
4. Check before you save: `nofire_check_workflow`, `nofire_check_skill`, `nofire_check_agent`. Fix every error they report.
5. Save with `nofire_create_workflow` or `nofire_save_workflow`, `nofire_create_skill` or `nofire_save_skill`, `nofire_create_agent` or `nofire_save_agent_draft`.
6. Test: `nofire_save_test_cases`, then `nofire_run_workflow_test`, `nofire_get_test_runs`, `nofire_get_test_coverage`.

Rules:
- The save tools do not ask the user. Before each save, tell the user in chat what you will save and wait for a yes.
- A save never publishes. Give the user the link the save returns and tell them to publish the agent on that page.
- If a call fails before it reaches NOFire AI, retry once. If it fails again, tell the user and stop.
- Say which metric and label names you checked with `nofire_discover_series` and which you did not.
