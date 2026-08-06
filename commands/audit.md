---
description: The site's technical health - what is holding pages back before any content is written
argument-hint: (optional - e.g. "what should I fix first")
allowed-tools: Bash, Read, Glob, Grep, WebFetch
---

Report on technical health. Focus: `$ARGUMENTS`

MentionLab crawls the site and re-checks it after every exploration pass. This is
the foundation: a page with no title tag or a site that answers in four seconds
will not rank, however good the article is.

Load the MentionLab skill and:

1. **Pull the audit:** `GET /api/v1/sites/:site/audit`.

   If `available` is `false`, the first crawl has not finished. Say so; it
   computes on its own, there is nothing to trigger.

   If `stale` is `true`, the check is over a month old. Mention it, and note the
   numbers may have moved.

2. **Lead with `healthScore`**, then break it into `scores`:
   - `seo`: titles, descriptions, headings, duplicates
   - `llm`: how readable and quotable the site is for AI engines
   - `speed`: how fast it answers

   One weak score out of three is the story. A site at 97 on SEO and 39 on speed
   has a speed problem, not an SEO problem, and saying "76 overall" hides that.

3. **Then what is concretely wrong:**
   - `summary` counts the recurring problems across the site: `missing_title`,
     `missing_desc`, `dup_titles`, `dup_meta`, `broken`, `redirects`, `thin`.
   - `checks` lists the global controls that pass or fail.
   - `pages` gives the worst pages with their own issues, each with a `priority`
     (`critical`, `warning`, `notice`). Sorted worst first, capped at 50.
   - `webVitals` and `responseMs` back up the speed score.

4. **Give a prioritised list, not a dump.** Three to five actions, `critical`
   first, and for each: what to fix, on which pages, and why it matters. A user
   who gets 50 lines fixes nothing.

5. **Be honest about who fixes what.** MentionLab writes and publishes articles;
   it does not edit the site's theme, its speed, or the pages it did not write.
   Most of what an audit finds is for the user or their developer. Say which
   items MentionLab will handle on its own (the articles it publishes carry their
   own titles and descriptions) and which ones it will not.

**What this command cannot do:** re-run the audit. It recomputes after each crawl
and on a monthly schedule, because a full pass costs real measurements. There is
no endpoint to force it.
