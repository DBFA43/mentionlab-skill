---
description: Publish a finished article to the connected site
argument-hint: [article title or id]
allowed-tools: Bash(curl:*), Bash(jq:*)
---

Publish: `$ARGUMENTS`

1. `GET /api/v1/sites/:site/articles?status=ready` and find the article.
2. Check the site's `publication.auto` with `GET /api/v1/sites/:site`. If
   automatic publishing is on, say so: the article may already be scheduled to
   go out by itself, and there is nothing to do.
3. `POST /api/v1/articles/:id/publish`.
4. Give back the published URL if the answer has one.

`no_channel` means no CMS is connected: the user publishes from the dashboard,
and you can hand them the markdown with `GET /api/v1/articles/:id`.
