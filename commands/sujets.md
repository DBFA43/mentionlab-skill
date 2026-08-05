---
description: Show the content plan (topics waiting, best first)
argument-hint: [number of topics]
allowed-tools: Bash(curl:*), Bash(jq:*)
---

Show the user their content plan.

`GET /api/v1/sites/:site/ideas?limit=$ARGUMENTS` (default 15).

For each topic give: the title, the measured monthly search volume, and the one
line of rationale. Sort as returned, best first. The volume is the reason a
topic is in the plan at all, so never drop it from the output.

If the plan is empty, say that the engine refills it on its own when the
reserve runs low, and that no action is needed.
