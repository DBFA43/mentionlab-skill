---
description: What is being written right now, and what is ready
allowed-tools: Bash(curl:*), Bash(jq:*)
---

`GET /api/v1/sites/:site/articles?limit=15`

Group the answer: in progress, ready to publish, published, failed.

For the ready ones, give the title and offer to publish. For those in progress,
give the keyword and remind that a full run takes around twenty minutes. Do not
poll in a loop.

Read out `reviewVerdict` when it is there: `pass` means the article cleared the
review that can block publication.
