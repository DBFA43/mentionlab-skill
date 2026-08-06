---
description: Push a finished article to the connected site
argument-hint: <article title or id>
allowed-tools: Bash, Read, Glob, Grep
---

Publish: `$ARGUMENTS`

Load the MentionLab skill and:

1. **Find the article and check it is ready.**
   `GET /api/v1/sites/:site/articles?status=ready`, then match on title or keyword. Only
   a `ready` article that is not already live can be published.

2. **Check whether it is about to publish itself.** `GET /api/v1/sites/:site` and read
   `publication.auto`. If it is true and the article has a `scheduledPublishAt`, tell
   the user when it goes out on its own and ask whether they still want it now. Many
   sites are set up so that nothing needs a manual push.

3. **Check there is somewhere to publish to.** `publication.channel` must not be `none`.
   If it is, say so before trying: the article has nowhere to go until the user connects
   their site in the dashboard.

4. **Publish.** This is a real action on the live site, so confirm with the user first
   unless they have already asked for it explicitly:
   ```bash
   curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
     "https://mentionlab.ai/api/v1/articles/$ID/publish" | jq .
   ```
   A `200` returns `{ "ok": true, "channel": "wordpress" }`.

5. **Handle the refusals properly.** All of them carry `instructions_for_agent`; follow
   it rather than improvising:
   - `not_ready`: still in production. Check again in a few minutes.
   - `already_published`: nothing to do, the URL is in `publishedUrl`.
   - `no_channel`: no site connected. Offer the fallback: read the markdown with
     `GET /api/v1/articles/:id` and let the user publish it by hand.

6. **Confirm where it landed.** Re-read the article and give the user the live URL.
   Do not claim it is online without that URL in hand.
