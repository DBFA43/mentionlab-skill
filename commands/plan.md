---
description: Show the content plan - topics waiting, with measured search volume, difficulty and the reason each was picked
argument-hint: (optional - e.g. "top 10", "everything about pricing")
allowed-tools: Bash, Read, Glob, Grep
---

Show the content plan. Focus: `$ARGUMENTS`

Load the MentionLab skill and:

1. Resolve the site (`GET /api/v1/me`; ask if there are several).
2. Pull the plan: `GET /api/v1/sites/:site/ideas?limit=50`. Topics already queued come
   first, then the rest by score.
3. Present the top topics as a table with, for each one: the keyword, its
   **`searchVolume`** (measured monthly demand from Google Ads, not an estimate), its
   `difficulty`, its `score`, and its `status` (`pending_review` waiting, or
   `queued_for_production` next up).
4. **Relay the `rationale`.** It is the one line explaining why the engine picked that
   topic. The reasoning is the product; a list of titles is not. If a topic already has
   `instructions`, show them too, so the user knows an angle is already set.
5. Put it in context: `GET /api/v1/sites/:site` for `rhythm`, `articlesPerMonth` and
   `quota.remaining`. A plan of 40 topics with 5 articles left this cycle is a different
   conversation than one with 24 left.
6. Offer the next step: `/write <topic>` to start one of them.

If the plan is empty, do not invent topics. It means the first discovery has not
finished, or every topic found has already been produced. Say which, and suggest
`POST /api/v1/sites/:site/run` to let the engine refill the plan.

Never present a topic the user asked about as missing without checking the plan first.
And if it genuinely is not there, explain why that is usually a good sign: no
measurable demand, or a collision with a page the site already has.
