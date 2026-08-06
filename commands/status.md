---
description: What is in production, what is ready to publish, what is already live
argument-hint: (optional - e.g. "ready", "failed", "this week")
allowed-tools: Bash, Read, Glob, Grep
---

Report on production. Filter: `$ARGUMENTS`

Load the MentionLab skill and:

1. Resolve the site, then pull the articles:
   `GET /api/v1/sites/:site/articles?limit=30` (add `status=in_progress`, `ready`,
   `published` or `failed` if `$ARGUMENTS` names one).

2. Group the answer into three lines the user actually cares about:
   - **In production**: how many, and for each the `phase` (`briefing`, `writing`,
     `reviewing`, `illustrating`) so they know where the run has got to. Roughly twenty
     minutes end to end.
   - **Ready and waiting**: finished, not yet live. Give the title and word count. If
     `scheduledPublishAt` is set, say when it goes out on its own.
   - **Published**: with `publishedUrl` so the user can click through.

3. **Say the review verdict out loud** for anything ready: `reviewVerdict: "pass"` means
   the article cleared its own review, which is the check standing between a draft and
   the site. An article that failed review is rewritten once, then reported rather than
   shipped.

4. Check `publication.auto` on the site (`GET /api/v1/sites/:site`). When it is true,
   ready articles publish by themselves after their review window, so do not offer to
   publish something by hand that is about to go out anyway. Say when it will go.

5. If something is `failed`, report it plainly with its keyword. Do not dress it up, and
   do not try to rewrite it yourself.

Do not dump raw JSON, and do not poll. If the user is waiting on a run, tell them when
to check back rather than calling the endpoint repeatedly.
