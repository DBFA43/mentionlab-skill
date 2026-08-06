---
description: Read one finished article in full, markdown and review report included
argument-hint: <article title or id>
allowed-tools: Bash, Read, Write, Glob, Grep
---

Read the article: `$ARGUMENTS`

Load the MentionLab skill and:

1. Find it. If `$ARGUMENTS` is an ID, use it directly. Otherwise
   `GET /api/v1/sites/:site/articles?limit=50` and match on the title or the keyword.
   If two articles match, ask which one rather than guessing.

2. Pull the full piece: `GET /api/v1/articles/:id`. It carries `markdown` (the article)
   and `reviewReport` (what the review found) on top of the usual fields.

3. Present it in this order:
   - Title, then the SEO title and `metaDescription` if they differ from it
   - Target `keyword`, `wordCount`, and `reviewVerdict`
   - Where it stands: ready, scheduled for `scheduledPublishAt`, or live at `publishedUrl`
   - The article itself (`jq -r .markdown`)

4. If the user asks about quality, read `reviewReport` rather than judging the text
   yourself. That report is what the review actually checked against the brief.

5. If the user wants changes, you can draft them, but be honest about two things: your
   version skips the review the rest of the piece went through, and MentionLab has no
   endpoint to take edited text back. Editing that sticks is done in the dashboard.

To save it locally, write the markdown to a file rather than pasting a long article
into the conversation.
