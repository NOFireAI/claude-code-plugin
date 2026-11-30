---
name: check-deploy-risk
description: Check how risky a deploy or merge is with NOFire AI before shipping. Use when the user asks if a change is safe to deploy, before merging a PR that touches production code, or asks about blast radius.
---

# Check a deploy's risk

1. Work out which service the change belongs to from the files changed. Confirm the exact name with `nofire_search_entities` (give `name`, and `cluster` if known).
2. Score it with `nofire_assess_deployment_risk` (`entity_name`, `cluster`). Report the score and level.
3. If the risk is high, or the user asks, call `nofire_analyze_blast_radius` (`entity_name`, `cluster`, optional `max_hops`) and list the downstream services a failure would reach.
4. Call `nofire_find_related_incidents` (`entity_name`, `cluster`, `days`). Set `days` to how long ago the code last changed. A service with recent incidents is riskier to change.
5. For recent activity on the service, use `nofire_get_entity_changes`. For a cluster-wide timeline, use `nofire_get_recent_deploys`.
6. Answer with: the risk level, the services affected, any recent incidents, and a rollout suggestion (for example canary first, or wait for a quiet window). Say which tool each fact came from.

If `nofire_search_entities` finds no match, say so and ask which service the user means. Do not invent a service name. An unknown cluster name returns a quiet result, not an error, so check the name first.
