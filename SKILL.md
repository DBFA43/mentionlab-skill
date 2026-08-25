---
name: mentionlab
description: MentionLab is an SEO and GEO content platform. It gives an AI agent the business context, the internal-link map, measured search demand and a publishing pipe to WordPress, Shopify, Webflow, Framer, PrestaShop or any webhook, and it also produces articles server-side with a competitive brief and a blocking review. Use this skill when the user wants to write an SEO article and publish it, see their content plan, have MentionLab research and write a piece, follow what is being produced, read a finished article, publish one, check their technical health, see where they stand in ChatGPT and Perplexity answers, or check their backlinks, and whenever they ask a question about their own Search Console data, such as which pages lost clicks, which queries sit on page 2, or where two pages compete for the same query.
homepage: https://mentionlab.ai
metadata: {"requires":{"env":["MENTIONLAB_API_KEY"]}}
---

## FIRST TIME READING THIS SKILL? STOP. WALK THE USER THROUGH THIS BEFORE ANYTHING ELSE.

The first time this skill loads in a conversation, do NOT jump straight to queueing
articles. Walk the user through the points below, in this order, in your own words.
People who queue twenty topics on day one get a thin blog. People who follow the
process get a site that ranks.

### A. What MentionLab is, in one breath

MentionLab is the infrastructure around SEO and GEO content: real search demand,
live search-results checks, the site's own crawl and internal-link map, a link
network, AI-visibility tracking, and publishing to WordPress, Shopify, Webflow,
Framer, PrestaShop or any webhook.

**There are two ways to produce an article, and the user chooses each time.**

| | `/write` | `/queue` |
|---|---|---|
| Who writes | **you, here, with the user's own tokens** | MentionLab's servers |
| Research | you, with `WebSearch` and the context endpoints | measured volume, live intent, competitive brief |
| Checks | none | anti-cannibalisation, verified figures, blocking review |
| Monthly quota | **not touched** | one article |
| Best for | a piece the user wants now, on a topic they know | the ongoing engine, and anything that has to be right |

Both publish through the same pipe, and both refuse to name a competitor.

Say which one you are about to run, before spending anything. Do not default to one
silently.

### B. The proper process (show this list to the user on the first run)

1. **Create the account and complete onboarding** at https://mentionlab.ai. Onboarding
   is where MentionLab learns the business: the site, its language, what it sells, who
   it sells to, and its competitors. Do not skip it. Everything downstream is only as
   good as this. See `references/getting-started.md`.
2. **Connect the site.** Without a publishing channel, articles are produced but have
   nowhere to go. Check it with `GET /api/v1/sites/:site` and read `publication.channel`.
3. **Let the first discovery finish.** MentionLab crawls the site, reads what already
   ranks, and builds a content plan. Until that plan exists, there is nothing to queue.
4. **Read the plan before touching anything.** `GET /api/v1/sites/:site/ideas`. Every
   topic carries a measured monthly search volume, a difficulty, a score and one line
   saying why it was picked. That is the reasoning you should relay to the user.
5. **Steer, do not override.** If the user wants a specific angle on a topic, set the
   instructions on that topic BEFORE queueing it. The angle then survives into the brief.
6. **Queue what matters, and let the rest run.** The engine already produces on its own
   schedule. Queueing is for the piece the user needs sooner, not for daily use.
7. **Read, then publish.** An article that cleared its own review carries
   `reviewVerdict: "pass"`. Read it, then publish it, or let it publish on schedule.

### C. What `/queue` adds that `/write` cannot (explain this clearly)

When MentionLab produces the article, these steps run server-side and none of them is
optional:

- **Measured search volume**, from Google Ads, per keyword. Never estimated.
- **Live search intent check** before a keyword is committed to.
- **A competitive brief** built from the pages that actually rank right now: their
  length, their structure, their formats. The target length is the competitors' median
  plus ten percent, not a number someone picked.
- **An anti-cannibalisation gate** against the site's existing pages and its Search
  Console data, so two articles never fight each other for the same query.
- **Facts verified at brief time.** Figures come from that verification pass, never
  from the model's memory.
- **A review that can BLOCK publication.** An article that fails is rewritten once,
  then reported rather than shipped.

An article you write with `/write` has none of that. It is stored with
`writtenBy: "agent"` and an empty `reviewVerdict`, and the dashboard shows it without
a review badge. **Never present it as an article produced by MentionLab.** Say plainly
what it skipped, once, when you hand it over.

That is not a reason to avoid `/write`. It costs nothing against the quota, and for a
topic the user already knows well it is often the right call. It is a reason to be
honest about which of the two they are getting.

### D. Slash commands

| Command | What it does |
|---|---|
| `/mentionlab` | Overview, account status, and the proper process above |
| `/mentionlab-setup` | Check the API key, confirm the site is connected, enable the other commands |
| `/audit` | Technical health plus Search Console: what holds pages back, which pages lose clicks, what sits on page 2 |
| `/plan` | The content plan: topics waiting, with volume, difficulty and reasoning |
| `/write <keyword>` | **You** write the article here, MentionLab publishes it. No quota used |
| `/queue <topic>` | **MentionLab** researches and writes it, with all its checks. Uses the quota |
| `/status` | What is being produced, what is ready, what is published |
| `/article <id>` | Read one finished article, markdown included |
| `/publish <id>` | Push a finished article to the connected site |
| `/visibility` | Where the site stands in ChatGPT, Perplexity and Gemini answers |
| `/links` | Links earned and given through the network |

If these commands are not available when the user types them, run `/mentionlab-setup`
(or copy this skill's `commands/*.md` into the project's `.claude/commands/` folder).

### E. Getting an account

No MentionLab account yet? Send the user to **https://mentionlab.ai**. The API key
appears in the dashboard afterwards, under Settings, tab **AI agent**.

---

## Setup

```bash
export MENTIONLAB_API_KEY=ml_live_your_key_here
```

**Make it stick.** An `export` dies with the terminal, and a user who comes back
tomorrow to a `401` will think the skill is broken. When the key has been validated
once (see below), persist it in the shell profile, then tell the user it is done:

```bash
RC="$HOME/.zshrc"; [ -n "$BASH_VERSION" ] && RC="$HOME/.bashrc"
grep -q "MENTIONLAB_API_KEY" "$RC" 2>/dev/null || \
  printf '\nexport MENTIONLAB_API_KEY=%s\n' "$MENTIONLAB_API_KEY" >> "$RC"
```

Never print the full key back to the user or into a file they might share.

No installation required. Every call uses `curl` and `jq`.

| Property | Value |
|----------|-------|
| **name** | mentionlab |
| **description** | SEO and GEO content platform: content plan, article production, review, illustration, CMS publishing |
| **allowed-tools** | Bash(curl:*), Bash(jq:*), Read, Write |

---

## API Base URL

All endpoints use: `https://mentionlab.ai/api/v1`

All requests require the header: `Authorization: Bearer $MENTIONLAB_API_KEY`

---

## Validate your API key

Before running any workflow, verify the key works. This call also gives you the site
IDs you will need for everything else:

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  https://mentionlab.ai/api/v1/me | jq .
```

**A `401` usually means the person has no MentionLab account yet.** That is the
normal first run: someone installs this skill, types a command, and has never signed
up. Do not treat it as a broken key.

Ask them which case they are in:

- **No account.** Send them to **https://mentionlab.ai/auth/sign-up**. Signing up is
  what creates their site, learns their business, and builds the first content plan.
  The API key appears afterwards in the dashboard, under Settings, tab AI agent.
  Nothing in this skill works before that, and there is no way around it: every call
  runs against their own account and their own content.
- **Account, wrong key.** They create a new one at the same place.

Either way they then run `export MENTIONLAB_API_KEY=ml_live_...`. Stop there and wait
for them to confirm. Do not retry, and do not invent a workaround. Once `/me` answers
`200`, persist the key in their shell profile (see Setup) so it survives the terminal.

The `401` body carries `instructions_for_agent` and `signup_url`, already written for
this. Relay them rather than improvising.

If the account has several sites, ask which one once, then reuse that ID for the rest
of the conversation. Never guess.

---

## Read this before you interpret any error

Every error response carries three fields, and the third one is the important one:

```json
{
  "error": "already_running",
  "message": "Ce sujet est deja en cours de production.",
  "instructions_for_agent": "Ce n'est pas une erreur : le sujet est deja en production. Dis-le simplement, et suis l'avancement avec GET /api/v1/sites/:site/articles. Ne remets pas le sujet en file."
}
```

- `error` is a stable code for your logic.
- `message` is already written for a human. Relay it as is.
- `instructions_for_agent` is what YOU should do next. Follow it. It exists because
  several of these responses are not failures at all, and an agent that treats them as
  failures either loops on the endpoint or tells the user something is broken when it
  is not.

Some responses also carry `dashboard_url`: the page where the human finishes the job.

---

## What you get

| Capability | How it works | Endpoint |
|---|---|---|
| **Account and sites** | Every site the key can reach, with quota, rhythm and publishing channel | `GET /me` |
| **One site** | The same, plus how many topics and articles it holds | `GET /sites/:site` |
| **Content plan** | Topics waiting to be produced, best first, with measured volume and the reason each was picked | `GET /sites/:site/ideas` |
| **Articles** | Everything produced, filterable by state | `GET /sites/:site/articles` |
| **One article** | The full piece, markdown and review report included | `GET /articles/:id` |
| **Business context** | What the site sells, to whom, its voice, and the competitors never to name. Read this before writing anything | `GET /sites/:site/context` |
| **Internal links** | The site's own pages to link to, ranked by closeness to the topic | `GET /sites/:site/internal-links?keyword=` |
| **Search Console** | The site's own Google data, this period vs the previous one: pages losing clicks, queries stuck on page 2, two pages competing for one query. Connected once in the dashboard | `GET /sites/:site/search-console` |
| **Submit an article** | Store an article you wrote here, ready to publish. No quota used | `POST /sites/:site/articles` |
| **Queue a topic** | Move a topic to the front of the production line | `POST /sites/:site/topics/:idea/queue` |
| **Steer a topic** | The angle and the points to cover, for that one topic | `POST /sites/:site/topics/:idea/instructions` |
| **Run now** | Ask the engine to look for something to do immediately | `POST /sites/:site/run` |
| **Publish** | Push a finished article to the connected channel | `POST /articles/:id/publish` |
| **AI visibility** | Where the site stands in ChatGPT, Perplexity, Gemini and AI Overviews answers, question by question, plus who gets cited instead | `GET /sites/:site/visibility` |
| **Tracked questions** | The buyer questions asked to the engines each week, and adding or removing one | `GET`/`POST /sites/:site/visibility/prompts` |
| **Technical health** | The site audit: titles, descriptions, duplicates, speed, worst pages | `GET /sites/:site/audit` |
| **Link network** | Links earned and given through the network | `GET /sites/:site/links` |

See section C for what `POST /sites/:site/articles` does not give you.

**Three things are read-only here on purpose, and asking again will not change it.**
The AI-engine scan and the technical audit both run on a schedule because each pass
costs real measurements across five engines and a full crawl; neither has a button in
the dashboard either. And the link-network switch lives on the Backlinks page and
nowhere else, so nothing can turn it back on behind the user's back. You read the
latest result; you do not trigger the spend.

Nothing in this API touches money or destroys anything: no subscription, no payment
method, no cancellation, no deletion. A stolen key cannot spend or destroy. Billing and
site deletion live in the dashboard, on purpose.

---

## Start here: the connection that matters

A site with no publishing channel produces articles that pile up unpublished. Check it
first, before promising the user anything will go live:

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE" | jq .publication
```

```json
{ "channel": "wordpress", "auto": true }
```

`channel` is `wordpress`, `shopify`, `webflow`, `framer`, `prestashop`, `webhook`, or
`none`. If it is `none`, the user connects their site in the dashboard. Until then,
`POST /articles/:id/publish` returns `no_channel` and the markdown from
`GET /articles/:id` is the fallback.

`auto` tells you whether finished articles publish by themselves after their review
window. When it is `true`, check before offering to publish something by hand: it may
be about to go out on its own.

---

## Platform tour: where things live

Users often ask "where do I see this?". Here is the map (more in
`references/platform-guide.md`):

| Page | What the user does there | API equivalent |
|---|---|---|
| **Dashboard** | Every site and its recent activity | `GET /me` |
| **Topics** | Review the content plan, queue or dismiss topics | `GET /sites/:site/ideas` |
| **Articles** | Read, edit and publish what has been produced | `GET /sites/:site/articles` |
| **Settings, Generation** | Rhythm, calls to action, brand voice, images | `GET /sites/:site` (read-only here) |
| **Settings, AI agent** | Create and revoke API keys, install this skill | not exposed, on purpose |
| **Settings, Billing** | Plan, invoices, cancellation | not exposed, on purpose |

---

## Core workflow A: you write it (`/write`)

MentionLab supplies the context and the pipe; the words are yours, and the quota is
untouched.

```bash
# 1. WHO AM I
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  https://mentionlab.ai/api/v1/me | jq .

# 2. BUSINESS CONTEXT: voice, what they sell, and who never to name
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/context" | jq .

# 3. INTERNAL LINKS: the site's own pages to weave in
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/internal-links?keyword=$KEYWORD" | jq .

# 4. READ THE TOP 3 RANKING PAGES with WebSearch/WebFetch, then WRITE the article
#    to a file. Match their depth, add what they all miss. Never name a competitor.

# 5. SUBMIT
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg md "$(cat article.md)" \
     '{keyword:"...", title:"...", meta_description:"...", markdown:$md}')" \
  "https://mentionlab.ai/api/v1/sites/$SITE/articles" | jq .

# 6. PUBLISH
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/articles/$ID/publish" | jq .
```

Step 4 is the one that decides whether the article ranks. Do not skip the reading.

## Core workflow B: MentionLab writes it (`/queue`)

The full path from "I want an article about X" to a published page:

```bash
# 1. WHO AM I: account + site IDs
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  https://mentionlab.ai/api/v1/me | jq .

# 2. THE SITE: quota, rhythm, publishing channel
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE" | jq .

# 3. THE PLAN: look for the topic before inventing one
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/ideas?limit=50" | jq .

# 4. STEER (optional, but do it BEFORE queueing)
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"instructions":"Angle: independent shops. Cover the 2026 rules and the cost."}' \
  "https://mentionlab.ai/api/v1/sites/$SITE/topics/$IDEA/instructions" | jq .

# 5. QUEUE IT
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/topics/$IDEA/queue" | jq .

# 6. FOLLOW IT (a few minutes apart, never in a tight loop)
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/articles?limit=10" | jq .

# 7. READ IT
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/articles/$ID" | jq -r .markdown

# 8. PUBLISH IT
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/articles/$ID/publish" | jq .
```

---

## Commands reference

### Account and sites

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  https://mentionlab.ai/api/v1/me | jq .
```

**Response:**
```json
{
  "email": "owner@example.com",
  "sites": [
    {
      "id": "k17abc...",
      "domain": "example.com",
      "businessName": "Example Ltd",
      "language": "en",
      "status": "active",
      "rhythm": "premium",
      "articlesPerMonth": 8,
      "quota": {
        "monthly": 30,
        "extraCredits": 0,
        "usedThisCycle": 6,
        "remaining": 24,
        "periodEnd": 1756598400000
      },
      "publication": { "channel": "wordpress", "auto": true }
    }
  ]
}
```

`GET /sites` returns the same list without the account email.

**`rhythm` decides how the monthly plan is spent**, and it is the first thing to check
when a user says "I am not getting enough articles":

| Rhythm | `articlesPerMonth` | What it means |
|---|---|---|
| `volume` | the full quota | Cover broad ground |
| `premium` | up to 8 | Fewer, deeper pieces aimed at harder keywords |
| `backlinks` | up to 5 | Formats built to earn links |

The user changes it in the dashboard, Settings, Generation. It is not settable here.

### One site

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE" | jq .
```

Same shape as above, plus:

```json
{ "counts": { "ideas": 41, "articles": 17 } }
```

`counts.ideas` is topics still waiting, not everything ever found.

### Content plan

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/ideas?limit=50" | jq .
```

**Query parameters:** `limit` (default 50, max 100).

**Response:**
```json
{
  "ideas": [
    {
      "id": "j57xyz...",
      "keyword": "best crm for independent shops",
      "suggestedTitle": "Which CRM actually fits an independent shop",
      "status": "pending_review",
      "intent": "commercial",
      "searchVolume": 880,
      "difficulty": 34,
      "score": 82,
      "cluster": "crm-choice",
      "rationale": "Real demand, no page on the site covers it, top results are thin.",
      "scheduledDate": null,
      "instructions": null
    }
  ]
}
```

Sorted with topics already queued first, then by score. `status` is `pending_review`
(waiting) or `queued_for_production` (next up).

**Present the volume, not just the titles.** `searchVolume` is measured monthly demand
from Google Ads, not an estimate, and it is the whole reason the topic is on the list.
`rationale` is the one line that tells the user why the engine picked it. Relay it.

If a topic the user asks for is absent from the plan, that usually means it has no
measurable demand, or it collides with a page the site already has. Both are good
reasons not to write it. Say so instead of forcing it.

### Articles

```bash
# everything, most recent first
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/articles?limit=30" | jq .

# only what is finished and not yet live
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/articles?status=ready" | jq .
```

**Query parameters:** `status` (`in_progress`, `ready`, `published`, `failed`),
`limit` (default 30, max 100).

**Response:**
```json
{
  "articles": [
    {
      "id": "m91def...",
      "status": "ready",
      "phase": "ready",
      "keyword": "best crm for independent shops",
      "title": "Which CRM actually fits an independent shop",
      "slug": "which-crm-independent-shop",
      "metaDescription": "Six tools compared on what an independent shop really needs.",
      "wordCount": 1840,
      "reviewVerdict": "pass",
      "startedAt": 1756512000000,
      "completedAt": 1756513200000,
      "publishedAt": null,
      "publishedUrl": null,
      "publishedTo": null,
      "scheduledPublishAt": 1756598400000,
      "coverImageUrl": "https://..."
    }
  ]
}
```

`status` is the state the user cares about. `phase` is the internal step
(`queued`, `briefing`, `writing`, `reviewing`, `illustrating`, `ready`, `failed`)
and is useful to say where a run has got to, without making it the headline.

`reviewVerdict: "pass"` means the article cleared its own review. That is worth saying
out loud: it is the check that stands between a draft and the site.

**Timing.** A full run takes roughly twenty minutes. Do not poll every ten seconds.
Check once, tell the user to come back, check again a few minutes later.

### One article

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/articles/$ID" | jq .
```

Same fields, plus `markdown` (the full article) and `reviewReport` (what the review
found). Use `jq -r .markdown` to read it in the terminal.

If the user asks you to rewrite a passage, you can, but be honest about what happens:
your version skips the review the rest of the piece went through, and MentionLab has no
way to take the text back. Editing that sticks is done in the dashboard.

### Steer a topic

Set the angle BEFORE queueing. Afterwards the brief is already built.

```bash
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"instructions":"Angle: independent shops, not chains. Cover the 2026 rules and the real cost."}' \
  "https://mentionlab.ai/api/v1/sites/$SITE/topics/$IDEA/instructions" | jq .
```

**Body:** `instructions`, required, kept to the first 2000 characters.
**Response:** `{ "ok": true }`

Good instructions name an angle, an audience, or points that must appear. They do not
try to rewrite the method: length, structure and formats are decided by what currently
ranks, and an instruction that fights that will lose.

### Queue a topic

```bash
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/topics/$IDEA/queue" | jq .
```

**Response:**
```json
{
  "queued": true,
  "started": true,
  "message": "La production de ce sujet a demarre. Compte une vingtaine de minutes."
}
```

Or:
```json
{
  "queued": true,
  "started": false,
  "message": "Ce sujet est en tete de file. Il partira au prochain creneau de production."
}
```

**`started: false` is a normal, successful outcome, not a failure.** MentionLab caps
how many articles start per day on purpose: it protects the quota and keeps production
costs sane. Do not loop on the endpoint to force a start, and do not report "first in
line" to the user as if something went wrong.

A `409` here means `already_running` or `already_produced`. Both mean the work is done
or under way. Read `instructions_for_agent` and follow it.

### Run now

```bash
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/run" | jq .
```

Asks the engine to look for something to do: a topic to produce, or a discovery pass to
refill the plan. **It does not force anything.** The engine keeps the last word on
quota, the daily cap, and trial limits.

```json
{ "started": false, "message": "Rien a lancer pour le moment : le creneau du jour est pris, le quota est consomme, ou la reserve de sujets se recharge." }
```

If a user asks whether they need to run this daily, the answer is no. The engine
already produces on its own schedule. This endpoint is for the impatient.

### Business context

Read this before writing a single word. It is what keeps an article on-business
instead of generically correct.

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/context" | jq .
```

**Response:**
```json
{
  "domain": "acme.com",
  "businessName": "Acme Ltd",
  "businessDescription": "...",
  "businessModel": "...",
  "brandVoice": "...",
  "expertiseAreas": ["..."],
  "coreServices": ["SEO audit", "monthly SEO retainer"],
  "subServices": ["..."],
  "excludedServices": ["paid ads"],
  "uniqueSellingPoints": ["..."],
  "targetAudience": "...",
  "geoZone": "France",
  "language": "fr",
  "competitors": ["rival.com", "other-rival.fr"],
  "writingRules": {
    "ctaLink": "https://acme.com/contact",
    "specialInstructions": "...",
    "includeToc": true,
    "internalLinking": true
  }
}
```

Three fields decide whether the piece is usable:

- **`competitors`: never name them, never link to them.** The server refuses the
  article if you do, and it is right to. This is a product guarantee, not a style
  preference.
- **`excludedServices`**: what the business does NOT sell. Implying otherwise creates
  a lead they cannot serve.
- **`language`**: write in this language, whatever language the user is speaking to
  you in.

### Internal links

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/internal-links?keyword=seo+audit&limit=20" | jq .
```

**Query parameters:** `keyword` (sorts by closeness to the topic), `limit` (default 20,
max 50).

**Response:**
```json
{
  "links": [
    { "url": "https://acme.com/seo-audit/", "title": "SEO audit", "metaDescription": "...", "cluster": "audit" }
  ],
  "recommended": 4,
  "total": 46
}
```

Include roughly `recommended` links. Place them inside substantive paragraphs, never
in a heading, never in the intro or conclusion. Descriptive anchor text, never "click
here", at least two paragraphs apart. Use the exact URLs returned.

### Submit an article you wrote

```bash
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg md "$(cat article.md)" '{
    keyword: "seo audit for small business",
    title: "What an SEO audit actually checks",
    meta_description: "The nine things a real SEO audit looks at, and what each one tells you.",
    markdown: $md
  }')" \
  "https://mentionlab.ai/api/v1/sites/$SITE/articles" | jq .
```

**Body:** `keyword`, `title` and `markdown` are required; `meta_description` is
optional but you should always send one (140 to 155 characters). Markdown, not HTML.
Write the article to a file and pass it with `jq -n --arg`, or long content will be
mangled by shell quoting.

**Response (200):**
```json
{
  "id": "k57...",
  "slug": "what-an-seo-audit-actually-checks",
  "wordCount": 1420,
  "status": "ready",
  "reviewVerdict": null,
  "writtenBy": "agent",
  "quotaUsed": false,
  "message": "Article enregistre. Il n'est pas passe par le brief..."
}
```

`quotaUsed: false` and `reviewVerdict: null` are the two facts to relay. See section C.

**`409 competitor_link`:** the article names or links one of the user's competitors.
Remove the mention and the link, then resubmit. There is no way around this check and
you should not look for one.

The article is now `ready`. Publish it with `POST /articles/:id/publish`.

### AI visibility

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/visibility" | jq .
```

**Response:**
```json
{
  "status": "ready",
  "score": 42,
  "lastRunAt": 1785211453664,
  "shareOfVoice": 12,
  "promptsTracked": 21,
  "promptsCited": 4,
  "history": [{ "date": 1780779683744, "score": 0 }],
  "prompts": [
    {
      "question": "best accounting software for freelancers",
      "cited": true,
      "mentioned": true,
      "position": 2,
      "byEngine": { "chatgpt": true, "perplexity": false }
    }
  ],
  "citedPages": [{ "url": "https://acme.com/blog/x", "mentions": 3 }],
  "competitors": [{ "domain": "rival.com", "mentions": 9 }]
}
```

`status` is `never_run`, `running`, `ready` or `failed`. The scan runs weekly on its
own. **There is no endpoint to trigger one**, on purpose: each pass queries five
engines and costs real money, which is also why the dashboard has no button either.

`cited` means an engine quoted the site with a link. `mentioned` means the brand was
named without a link. The gap between the two is the whole GEO game.

Lead with `promptsCited` out of `promptsTracked`: it is the concrete number. `score`
and `shareOfVoice` are context.

### Tracked questions

```bash
# list
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/visibility/prompts" | jq .

# track one more
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question":"best accounting software for freelancers"}' \
  "https://mentionlab.ai/api/v1/sites/$SITE/visibility/prompts" | jq .

# stop tracking one
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/visibility/prompts/$ID/remove" | jq .
```

**Response to the list call:**
```json
{
  "prompts": [
    { "id": "js7...", "question": "best crm for small business", "active": true, "addedBy": "mentionlab" }
  ],
  "limit": 25
}
```

The two write calls answer short, and do NOT return the list: adding gives
`{ "ok": true, "id": "js7...", "message": "..." }`, removing gives `{ "ok": true }`.
Call the list again if you want to show the user where they stand.

`addedBy` is `mentionlab` for the questions generated at onboarding, `you` for the
ones added through this API. Cap of 25: past that, each scan costs without teaching
anything new, and `already_tracked` / `limit_reached` come back as `409`.

A new question joins the next weekly pass; it is not scanned on the spot. Say so.

**Add questions a buyer would type**, not brand questions. "Is [brand] any good"
teaches nothing. "Best accounting software for freelancers" is where the business
either appears or does not.

### Technical health

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/audit" | jq .
```

**Response:**
```json
{
  "available": true,
  "checkedAt": 1785211453664,
  "stale": false,
  "healthScore": 76,
  "scores": { "seo": 97, "llm": 93, "speed": 39 },
  "responseMs": 1140,
  "webVitals": { "lcp": 2.4, "cls": 0.02, "tbt": 180, "fcp": 1.1, "si": 3.2 },
  "pagesWithIssues": 9,
  "summary": {
    "missing_title": 0, "missing_desc": 7, "dup_titles": 0,
    "dup_meta": 0, "broken": 0, "redirects": 11, "thin": 1
  },
  "checks": [{ "label": "Meta descriptions", "ok": false }],
  "pages": [
    {
      "url": "https://acme.com/case-studies/x",
      "score": 56,
      "issues": [{ "label": "Missing meta description", "priority": "warning" }]
    }
  ]
}
```

`available: false` means the first crawl has not finished. `stale: true` means the
check is over a month old. It recomputes after every crawl and on a monthly
schedule; **there is no endpoint to force it.**

Break `healthScore` into its three parts before commenting. A site at 97 on SEO and
39 on speed has a speed problem, and "76 overall" hides that.

`pages` is already sorted worst first and capped at 50. Give the user three to five
prioritised actions, not the list.

### Search Console

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/search-console?days=28" | jq .
```

`days` = length of the window, 7 to 90, default 28. The window ends three days ago
(Google's own lag) and is compared with the window of the same length just before it.
No country filter: the site is read as Google sees it, wherever its visitors are.

**Response (trimmed):**
```json
{
  "connected": true,
  "property": "sc-domain:acme.com",
  "period": { "start": "2026-07-22", "end": "2026-08-18", "days": 28 },
  "previousPeriod": { "start": "2026-06-24", "end": "2026-07-21" },
  "totals": { "clicks": 1840, "impressions": 96200, "ctr": 0.019, "position": 14.2 },
  "previousTotals": { "clicks": 2105, "impressions": 91800, "ctr": 0.023, "position": 13.1 },
  "losingPages": [
    { "url": "https://acme.com/blog/pricing-guide", "clicksLost": 212, "clicks": 318,
      "previousClicks": 530, "position": 9.8, "previousPosition": 5.1 }
  ],
  "quickWins": [
    { "query": "acme vs competitor", "url": "https://acme.com/compare", "impressions": 2900,
      "clicks": 31, "position": 12.4 }
  ],
  "cannibalisation": [
    { "query": "invoice template", "pages": [
      { "url": "https://acme.com/templates/invoice", "impressions": 1400, "clicks": 60, "position": 8.2 },
      { "url": "https://acme.com/blog/invoice-template", "impressions": 900, "clicks": 12, "position": 11.9 }
    ] }
  ],
  "pages": [ { "url": "...", "clicks": 318, "previousClicks": 530, "deltaClicks": -212, "position": 9.8, "previousPosition": 5.1, "impressions": 9100, "previousImpressions": 8800, "ctr": 0.035 } ],
  "queries": [ { "query": "...", "clicks": 90, "previousClicks": 70, "deltaClicks": 20, "position": 6.1, "previousPosition": 7.4, "impressions": 3000, "previousImpressions": 2600, "ctr": 0.03 } ],
  "queryPages": [ { "query": "...", "url": "...", "clicks": 12, "impressions": 900, "ctr": 0.013, "position": 11.9 } ]
}
```

`connected: false` means Search Console is not linked on this site yet (or the link
expired). The response carries `instructions_for_agent` and the dashboard URL where
the user connects Google in one click. Do not estimate anything in its place.

Three readings are precomputed so you never have to re-derive them:

- **`losingPages`**: pages ranked by clicks lost in absolute volume, worst first. This
  is the answer to "which pages lost the most clicks?". A page that lost 80% of 12
  clicks is not the story; a page that lost 200 clicks is. Compare `position` with
  `previousPosition` to say whether it is a ranking drop or a demand drop.
- **`quickWins`**: queries in average position 11 to 20 with at least 50 impressions,
  with the page Google shows for them. Page 2 earns almost nothing; the same page in
  position 5 can earn ten times more. This is where to reoptimise first.
- **`cannibalisation`**: queries where two or more of the site's pages each have 50+
  impressions. Designate the page with the better position AND the better CTR as the
  target; the other one gets an internal link to it, or is merged. Never suggest
  deleting a page that receives clicks.

`pages`, `queries` (both with deltas, capped at 300 and 500) and `queryPages`
(capped at 1000) are the raw material for anything else: low-CTR pages for their
position, dead pages (impressions, zero clicks), new queries, intent mismatch.

Always state the window you read (`period`) and the coverage (how many pages the
response holds versus the site) before drawing a conclusion.

### Link network

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/links" | jq .
```

**Response:**
```json
{
  "optedIn": true,
  "receivedCount": 3,
  "givenCount": 5,
  "received": [
    { "fromDomain": "partner.com", "toUrl": "https://acme.com/blog/x", "anchor": "...", "date": 1756512000000 }
  ]
}
```

Read `optedIn` first: when it is `false` everything else is zero, and that is the
explanation. The switch is on the Backlinks page in the dashboard. **No endpoint
flips it**, so nothing turns the network back on behind the user's back.

The network works on reciprocity: a site that gives nothing receives little. Links
arrive as partner articles get written, never on demand. Do not promise a number or
a date.

### Publish

```bash
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/articles/$ID/publish" | jq .
```

**Response:** `{ "ok": true, "channel": "wordpress" }`

Only works on a `ready` article that is not already live. Failure modes, all of them
carrying `instructions_for_agent`:

| Code | Meaning |
|---|---|
| `not_ready` | Still in production. Check again in a few minutes. |
| `already_published` | Already live. The URL is in `publishedUrl`. |
| `no_channel` | No site connected. The markdown is the fallback. |

---

## Error handling

```json
{ "error": "code", "message": "human text", "instructions_for_agent": "what you do next" }
```

| Status | Codes | What it means |
|---|---|---|
| 400 | `invalid_body` | The JSON body is malformed or a required field is missing. |
| 401 | `missing_key`, `invalid_key` | No key, wrong key, or a revoked key. Stop, do not retry. |
| 402 | `subscription_inactive` | The site's subscription is no longer active (cancelled, paused or unpaid). Every endpoint for that site answers the same. Tell the person, point them to the dashboard to reactivate, and stop. Do not retry, do not try another route. |
| 404 | `not_found` | No such site or article on this account. Re-read `GET /me`. |
| 404 | `unknown_route` | The URL itself is wrong. Re-read the route list above, and check the HTTP method. |
| 409 | `already_running`, `already_produced`, `already_published`, `not_ready`, `no_channel`, `already_tracked`, `limit_reached` | The state does not allow this call. Usually not a failure. |
| 409 | `onboarding_incomplete` | The site never finished its setup in MentionLab. Tell the person to finish it in the dashboard, then stop. |
| 409 | `competitor_link` | The submitted article names or links a competitor. Remove both and resubmit. |
| 429 | `rate_limited` | Too many calls. Wait the seconds named in the message, retry once. |
| 500 | `internal_error` | Our side. Retry once after a few seconds, then stop. |

Follow `instructions_for_agent` rather than improvising. It is written per case and is
the only thing that knows whether a 409 means "wait" or "nothing to do".

---

## Rate limits

One budget per API key: **120 points per rolling minute**.

| Call type | Cost |
|---|---|
| Any `GET` | 1 point |
| `queue`, `instructions`, `run`, `publish`, submitting an article, tracked-question changes | 10 points |

So 120 reads a minute, or a dozen operations that start real work. Well above any
honest use, and low enough that a runaway loop stops itself. A `429` tells you how many
seconds to wait; wait them and retry once. Never loop.

---

## Tips

- Call `GET /me` first, always. It validates the key and gives you the site IDs in one
  round trip.
- Look in the plan before writing anything. A topic from the plan has already cleared
  volume, intent and cannibalisation. A topic invented in the chat has cleared nothing.
- Read `rhythm` and `quota.remaining` before promising a user more articles.
- Read `publication.auto` before offering to publish by hand.
- A question about the site's own traffic, clicks, positions or queries is a Search
  Console question: call `GET /sites/:site/search-console` and answer with the real URLs.
  Never answer it from memory or from a generic SEO rule.
- Relay `rationale` and `searchVolume` when you present topics. The reasoning is the
  product; a list of titles is not.
- Answer in the language the user writes to you in. This file is in English; that says
  nothing about which language the user speaks or which language their articles are in.

---

## Need an account?

Sign up at **https://mentionlab.ai**. The API key is in the dashboard afterwards, under
Settings, tab AI agent.
