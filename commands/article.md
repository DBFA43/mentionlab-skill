---
description: Read a finished article in full
argument-hint: <article title or id>
allowed-tools: Bash(curl:*), Bash(jq:*)
---

Read: `$ARGUMENTS`

Find the article with `GET /api/v1/sites/:site/articles`, then
`GET /api/v1/articles/:id` for the full markdown.

Show the title, the SEO title and meta description, the word count, and the
article itself. If the user wants changes, you can suggest them, but say
plainly that MentionLab has no endpoint to take edited text back: editing is
done in the dashboard, and your version would skip the review that the rest of
the article went through.
