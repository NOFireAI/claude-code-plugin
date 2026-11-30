---
name: read-investigation
description: Read what NOFire AI found when it investigated an incident, and explain the root cause. Use when the user asks why something broke, what caused an incident, or what NOFire AI found for a service.
---

# Read an investigation

1. Find the service with `nofire_search_entities` if the user gave a rough name.
2. Call `nofire_find_related_incidents` (`entity_name`, `cluster`, `days`). Use `require_root_cause` to keep only investigations with a root cause, and `user_validated_only` to keep only causes a person confirmed. `min_confidence` (0.0 to 1.0) filters weak guesses.
3. For each incident, report: when it happened, the root cause NOFire AI found, how confident it is, and whether a person confirmed it. Do not state an unconfirmed cause as fact.
4. To see what led up to it, call `nofire_get_entity_changes` for the same service and `nofire_get_entity_dependencies` for what it depends on.
5. If the user wants more context, `nofire_search_knowledge` searches the team's knowledge entries, and `nofire_get_cluster_summary` gives the cluster's current health.
6. Finish with the likely cause, the evidence for it, and what to check or change next. Link to the investigation in NOFire AI when a result gives a link.

If nothing comes back, say that no investigation matched, and give the service, cluster and period you searched.
