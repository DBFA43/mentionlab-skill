---
name: mentionlab
description: MentionLab researches, writes, reviews and publishes SEO and GEO blog articles for a website, on autopilot. Use this skill when the user wants to see their content plan, start an article on a topic, check what is being written, read a finished article, or publish one to their site. The writing itself runs on MentionLab's servers, not here.
homepage: https://mentionlab.ai
metadata: {"requires":{"env":["MENTIONLAB_API_KEY"]}}
---

# MentionLab

MentionLab is a content engine for a website. It measures real search demand,
checks what already ranks, writes the article, reviews it against its own brief,
illustrates it and publishes it to the connected CMS. It runs on a schedule
without anyone asking.

This skill is the **remote control**. It does not write articles.

## Read this before your first command

**You do not write the articles.** That is the single most important thing to
understand about this skill, and it is deliberate.

Every MentionLab article goes through a server-side pipeline: measured search
volume from Google Ads, live SERP intent check, a competitive brief built from
the pages that currently rank, an anti-cannibalisation gate against the site's
existing pages and its Search Console data, facts verified at brief time, then a
review that can BLOCK publication. None of that is in this file, and none of it
can run here.

So when the user says "write me an article about X", you do not open a draft.
You queue the topic and the pipeline takes it from there, in about twenty
minutes. Your job is to pick the right topic, follow the run, read the result
and publish it.

If the user explicitly wants to write something themselves, that is fine, but
tell them plainly that it will not go through the brief, the cannibalisation
check or the review, and that MentionLab has no endpoint to accept outside text.

**Speak the user's language.** This file is in English; answer in whatever
language the user writes to you in.

## Setup

The user needs an API key from their MentionLab settings, under **AI agent**.

```bash
export MENTIONLAB_API_KEY=ml_live_...
```

Check it works, and get the site IDs at the same time:

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  https://mentionlab.ai/api/v1/me | jq .
```

A `401` means the key is wrong or was revoked. Send the user to
https://mentionlab.ai/dashboard, Settings, AI agent. Do not retry.

If the user has several sites, ask which one once, then reuse that ID for the
rest of the conversation.

## API

Base: `https://mentionlab.ai/api/v1` · Header: `Authorization: Bearer $MENTIONLAB_API_KEY`

| Call | What it gives you |
|---|---|
| `GET /me` | The account and every site: quota, rhythm, publishing channel |
| `GET /sites/:site` | One site in detail, plus how many topics and articles it has |
| `GET /sites/:site/ideas?limit=50` | The content plan: topics waiting, best first |
| `GET /sites/:site/articles?status=&limit=30` | Articles. `status` is `in_progress`, `ready`, `published` or `failed` |
| `GET /articles/:id` | One article, markdown included |
| `POST /sites/:site/run` | Ask the engine to look for something to do now |
| `POST /sites/:site/topics/:idea/queue` | Move a topic to the front of the queue |
| `POST /sites/:site/topics/:idea/instructions` | Angle and points to cover for that one topic. Body: `{"instructions":"..."}` |
| `POST /articles/:id/publish` | Publish a finished article to the connected site |

Errors come back as `{"error":"code","message":"..."}` with a real HTTP status.
Show the `message` to the user as is; it is already written for a human.

There is no endpoint to submit an article you wrote. That is not an oversight.

## The four things people actually ask for

### "What is planned?"

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/ideas?limit=20" | jq .
```

Each topic carries its measured monthly search volume, its difficulty, its
score and one line explaining why it was picked. Present the top ones with the
volume, not just the titles: that number is the whole point.

### "Write about X"

Look for X in the plan first. It is almost always already there, and a topic
from the plan has passed the volume, intent and cannibalisation checks.

```bash
# 1. find the topic id in /ideas, then:
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/topics/$IDEA/queue" | jq .
```

The answer tells you whether it started (`"started": true`) or is simply first
in line. **Both are normal.** MentionLab caps how many articles start per day,
on purpose: it protects the quota and keeps costs sane. Do not loop on the
endpoint to force it, and do not present "first in line" as a failure.

If the user has a specific angle in mind, set it BEFORE queueing:

```bash
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"instructions":"Angle: the case of small shops. Cover the 2026 rules."}' \
  "https://mentionlab.ai/api/v1/sites/$SITE/topics/$IDEA/instructions"
```

If X is genuinely absent from the plan, say so. It usually means the topic has
no measurable search demand, or it collides with a page the site already has.
Both are good reasons not to write it.

### "Where is my article?"

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/articles?limit=10" | jq .
```

`in_progress` means the pipeline is running: brief, writing, review,
illustration. Roughly twenty minutes end to end. Do not poll every ten seconds;
tell the user to come back, or check again after a few minutes.

`reviewVerdict` is worth reading out: `pass` means the article cleared its own
review. An article that failed review is retried once, then reported.

### "Publish it"

```bash
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/articles/$ID/publish" | jq .
```

Only works on a `ready` article. If the site has no connected channel, you get
`no_channel`: the user publishes manually from the dashboard, and the article's
markdown is available through `GET /articles/:id`.

Many sites publish automatically after a short review window. Check the site's
`publication.auto` before offering to publish something that is about to go out
on its own.

## Reading a finished article

`GET /articles/:id` returns the markdown. Useful when the user wants to read it
in the terminal, copy it somewhere, or check a passage.

If they ask you to rewrite part of it, you can, but be honest: your version
skips the review that the rest of the article went through, and MentionLab
cannot take the text back. Editing is done in the dashboard.

## Things worth knowing

**Rhythm.** Each site picks how it spends its plan: broad coverage (the full
monthly quota), a handful of high-competition pieces, or a few link-earning
formats. `GET /sites/:site` shows it in `rhythm` and `articlesPerMonth`. If a
user complains about volume, check this first.

**Quota.** `quota.remaining` is what is left in the current cycle. When it hits
zero, nothing new starts until renewal, and `run` will politely say so.

**The engine already runs.** MentionLab produces on its own schedule. `run` is
there for the impatient, not because anything is required. If a user asks
whether they need to trigger it daily, the answer is no.

**What this skill cannot do.** Billing, subscription, cancellation, deleting a
site: none of it exists in this API, by design. Send the user to the dashboard.
