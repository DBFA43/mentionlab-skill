---
description: Where the site stands in AI answers - ChatGPT, Perplexity, Gemini - and which questions are being tracked
argument-hint: (optional - e.g. "add: best CRM for florists", "who beats me")
allowed-tools: Bash, Read, Glob, Grep
---

Report on AI visibility. Intent: `$ARGUMENTS`

MentionLab asks real buyer questions to the AI engines every week and records who
gets cited. This is the GEO side of the product: not "do I rank on Google", but
"does ChatGPT recommend me when someone asks".

Load the MentionLab skill and:

1. **Pull the picture:** `GET /api/v1/sites/:site/visibility`.

   Read `status` first:
   - `never_run`: no scan yet. The scan runs weekly on its own; say so rather than
     implying something is broken.
   - `running`: a scan is in progress. Come back later, do not poll.
   - `ready`: the numbers below are real.
   - `failed`: report it plainly.

2. **Give the three numbers that matter**, in plain words:
   - `score`: overall visibility in AI answers.
   - `promptsCited` out of `promptsTracked`: on how many questions the site is
     actually cited. This is the concrete one, lead with it.
   - `shareOfVoice`: the share of citations the site takes versus everyone else
     appearing on the same questions.
   Add the trend from `history` if there are at least two points: rising, flat or
   falling matters more than the absolute number.

3. **Then the useful detail:**
   - `prompts`: question by question, `cited` (the site is quoted, with a link),
     `mentioned` (the brand is named but not quoted) or neither. `byEngine` breaks
     it down per engine when available.
   - `citedPages`: which pages the engines actually quote. These are the pages
     worth reinforcing and linking to.
   - `competitors`: the domains that come up instead. Name them factually, do not
     editorialise.

4. **Manage the tracked questions** when the user asks:
   ```bash
   # see them
   curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
     "https://mentionlab.ai/api/v1/sites/$SITE/visibility/prompts"

   # track one more (limit 25)
   curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
     -H "Content-Type: application/json" \
     -d '{"question":"best accounting software for freelancers"}' \
     "https://mentionlab.ai/api/v1/sites/$SITE/visibility/prompts"

   # stop tracking one
   curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
     "https://mentionlab.ai/api/v1/sites/$SITE/visibility/prompts/$ID/remove"
   ```

   `addedBy` tells you where a question came from: `mentionlab` for the ones
   generated at onboarding, `you` for the ones added here.

   **Add the questions a buyer would actually type**, not brand questions. "Is
   [brand] any good" teaches nothing; "best accounting software for freelancers"
   is where the business either appears or does not. At the limit of 25, ask which
   one to drop rather than insisting.

5. **A new question is not scanned immediately.** It joins the weekly pass. Say
   that clearly instead of letting the user refresh for nothing.

**What this command cannot do:** trigger a scan. The scan runs on a schedule, on
purpose, because each pass queries five engines and costs real money. There is no
endpoint for it and asking again will not produce one.

If the user wants to improve the score, the lever is content: the topics that
answer those questions. Point them at `/plan` and `/write`, not at rescanning.
