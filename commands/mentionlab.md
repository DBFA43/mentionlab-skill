---
description: Overview of the site, its content plan and what is running
allowed-tools: Bash(curl:*), Bash(jq:*)
---

Load the MentionLab skill and give the user a short status of their site.

1. `GET /api/v1/me` to get the account and the site IDs. If there is more than
   one site and the conversation has no site yet, ask which one.
2. `GET /api/v1/sites/:site` for the quota, the rhythm and the publishing
   channel.
3. `GET /api/v1/sites/:site/articles?limit=5` for what is running or ready.

Report in a few lines: how many articles this cycle, how many left, what is in
progress, what is ready to publish. Mention search volumes when you list topics.
Do not dump raw JSON.
