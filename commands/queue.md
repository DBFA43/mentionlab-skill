---
description: Have MentionLab research and write an article - full pipeline, uses the monthly quota
argument-hint: <topic or keyword>
allowed-tools: Bash, Read, Glob, Grep
---

Have MentionLab produce an article on: `$ARGUMENTS`

Load the MentionLab skill and follow the Core Workflow. **You do not write this
article.** You pick the right topic, set the angle, and hand it to the engine.

This is the paid path and the one that carries the guarantees: measured search
volume, live intent check, a brief built from the pages that currently rank,
anti-cannibalisation against the site's own pages, verified figures, and a review
that can block publication. It draws on the monthly quota.

If the user would rather write it here and now with their own tokens, that is
`/write`. It is free of quota and free of all those checks. Say which one you are
about to run before spending anything.

1. **Look in the plan first.** `GET /api/v1/sites/:site/ideas?limit=100` and find the
   topic closest to `$ARGUMENTS`. A topic from the plan has already cleared measured
   volume, live intent and the cannibalisation check. A topic invented in this chat has
   cleared nothing. Show the user the match you found, with its `searchVolume` and its
   `rationale`, and confirm it is the right one before spending anything.

2. **If nothing in the plan matches**, say so plainly and explain what it means: no
   measurable search demand, or a collision with a page the site already covers. Both
   are good reasons not to write it. Offer the two nearest topics from the plan instead.
   Do not try to force a keyword that the engine deliberately did not pick.

3. **Set the angle BEFORE queueing** (afterwards the brief is already built). Only if
   the user has something specific in mind:
   ```bash
   curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"instructions":"Angle: ... Audience: ... Must cover: ..."}' \
     "https://mentionlab.ai/api/v1/sites/$SITE/topics/$IDEA/instructions"
   ```
   Good instructions name an angle, an audience, or points that must appear. They do not
   try to set the length, the structure or the formats: those are decided by the pages
   that currently rank, and an instruction fighting that will lose.

4. **Queue it:** `POST /api/v1/sites/:site/topics/:idea/queue`.

5. **Read the answer properly.** `started: true` means production has begun, roughly
   twenty minutes end to end. **`started: false` is also a success**: the topic is first
   in line and will go at the next production slot. MentionLab caps how many articles
   start per day on purpose, to protect the quota and keep costs sane. Never loop on the
   endpoint to force a start, and never report "first in line" as a failure.

6. **A `409` is usually not a failure either.** `already_running` means it is being
   written right now; `already_produced` means it has already given an article. Follow
   the `instructions_for_agent` field and point the user to the existing piece instead.

7. **Follow it** with `GET /api/v1/sites/:site/articles?limit=10`, a few minutes apart.
   Never poll in a tight loop. Tell the user roughly when to come back.

Before promising anything, check `quota.remaining` on the site. If the cycle is spent,
say so: nothing new starts until renewal, and that is not a bug.
