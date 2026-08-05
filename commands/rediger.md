---
description: Start an article on a topic from the plan
argument-hint: <topic or keyword>
allowed-tools: Bash(curl:*), Bash(jq:*)
---

Start an article about: `$ARGUMENTS`

1. `GET /api/v1/sites/:site/ideas?limit=50` and find the closest topic. Do NOT
   invent one: a topic from the plan has already passed the search volume,
   intent and cannibalisation checks.
2. If the user gave an angle, POST it to
   `/sites/:site/topics/:idea/instructions` first.
3. `POST /api/v1/sites/:site/topics/:idea/queue`.
4. Report honestly: `started: true` means it is running now, about twenty
   minutes. `started: false` means it is first in line and will go out at the
   next slot. Do not loop to force it.

If nothing in the plan matches `$ARGUMENTS`, say so and explain why that is
usually a good sign: either no measurable demand, or the site already covers it.
Offer the closest topics that do exist.
