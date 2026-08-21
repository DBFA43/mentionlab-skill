## Install as a skill

```bash
npx skills add DBFA43/mentionlab-skill
```

# MentionLab SEO Skill

Drive an SEO and GEO content engine from the AI agent you already use. MentionLab
provides the infrastructure: the site's own Search Console data, measured search
demand, live search-results checks, a competitive brief, article production, a review
that can block publication, generated illustrations, and publishing to WordPress,
Shopify, Webflow, Framer, PrestaShop or any webhook.

Works in Claude Code, Cursor, Codex, and any agent that can run `curl`.

## Quick start

```bash
export MENTIONLAB_API_KEY=ml_live_your_key_here

curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  https://mentionlab.ai/api/v1/me | jq .
```

No installation needed for the API. The skill uses `curl` and `jq`. The first time it
loads, it walks the user through the proper process: account and onboarding, connect the
site, let the first discovery finish, read the plan, steer, queue, publish.

## Two ways to produce an article

**`/write` - you write it.** MentionLab hands you the business context, the pages to
link to, and the publishing pipe. Your agent writes the words with your own tokens.
It does not touch your monthly quota.

**`/queue` - MentionLab writes it.** The full pipeline runs server-side, with steps
that are not optional:

- Search volume measured through Google Ads, per keyword, never estimated
- Search intent verified live before a keyword is committed to
- A competitive brief built from the pages that rank right now: length, structure, formats
- An anti-cannibalisation gate against the site's own pages and its Search Console data
- Figures verified at brief time, never recalled from memory
- A review that can block publication, with one rewrite before anything is reported

An article submitted through `/write` has none of those checks. It is stored with
`writtenBy: "agent"` and no review verdict, and the skill is instructed to say so
rather than pass it off as MentionLab output. Both paths publish through the same
pipe, and both refuse to name a competitor.

## Slash commands

| Command | What it does |
|---|---|
| `/mentionlab` | Overview, account status, and the proper process |
| `/mentionlab-setup` | Check the API key, confirm the site is connected, enable the commands |
| `/audit` | Technical health plus Search Console: what holds pages back, which pages lose clicks, what sits on page 2 |
| `/plan` | The content plan: topics waiting, with measured volume, difficulty and reasoning |
| `/write <keyword>` | **You** write the article here, MentionLab publishes it. No quota used |
| `/queue <topic>` | **MentionLab** researches and writes it, with all its checks. Uses the quota |
| `/status` | What is in production, what is ready, what is published |
| `/article <id>` | Read one finished article, markdown included |
| `/publish <id>` | Push a finished article to the connected site |
| `/visibility` | Where the site stands in ChatGPT, Perplexity and Gemini answers |
| `/links` | Links earned and given through the network |

Command files live in `commands/`. If your installer does not register them
automatically, run `/mentionlab-setup` or copy `commands/*.md` into your project's
`.claude/commands/` folder.

## Commands (raw API)

```bash
# Account and site IDs
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  https://mentionlab.ai/api/v1/me | jq .

# One site: quota, rhythm, publishing channel
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE" | jq .

# The content plan
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/ideas?limit=50" | jq .

# Business context: voice, what they sell, competitors to never name
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/context" | jq .

# Pages to link to, ranked by closeness to the topic
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/internal-links?keyword=seo+audit" | jq .

# Submit an article you wrote yourself (no quota used)
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg md "$(cat article.md)" \
     '{keyword:"seo audit", title:"...", meta_description:"...", markdown:$md}')" \
  "https://mentionlab.ai/api/v1/sites/$SITE/articles" | jq .

# Steer a topic BEFORE queueing it
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"instructions":"Angle: independent shops. Cover the 2026 rules and the real cost."}' \
  "https://mentionlab.ai/api/v1/sites/$SITE/topics/$IDEA/instructions" | jq .

# Queue it
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/topics/$IDEA/queue" | jq .

# Follow production
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/articles?status=ready" | jq .

# Read one article
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/articles/$ID" | jq -r .markdown

# Publish it
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/articles/$ID/publish" | jq .

# Where you stand in ChatGPT, Perplexity and Gemini answers
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/visibility" | jq .

# Track one more buyer question (limit 25)
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question":"best accounting software for freelancers"}' \
  "https://mentionlab.ai/api/v1/sites/$SITE/visibility/prompts" | jq .

# Technical health of the site
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/audit" | jq .

# Search Console, this window vs the previous one: pages losing clicks,
# queries stuck on page 2, two pages competing for one query
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/search-console?days=28" | jq .

# Links earned and given through the network
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/links" | jq .
```

## No account yet?

That is the normal first run. A `401` on the very first call means the person has
never signed up, not that something is broken. The response says so and carries the
link:

```json
{
  "error": "missing_key",
  "instructions_for_agent": "Ask first whether they have a MentionLab account. If not, send them to sign up...",
  "signup_url": "https://mentionlab.ai/auth/sign-up"
}
```

Signing up is what creates the site, learns the business, and builds the first
content plan. The API key appears afterwards in the dashboard, under Settings, tab
AI agent. Nothing here works before that, by design: every call runs against the
user's own account and their own content.

## Read-only on purpose

Three things cannot be triggered from here, and it is deliberate:

- **The AI-engine scan** runs weekly. Each pass queries five engines.
- **The technical audit** recomputes after every crawl and monthly. A pass is a full crawl.
- **The link-network switch** lives on its dashboard page and nowhere else, so nothing turns it back on behind the user's back.

You read the latest result; you do not trigger the spend. Neither has a button in the
dashboard either, so this is not an API gap.

## Errors tell your agent what to do

Every error carries a stable code, a message already written for a human, and an
`instructions_for_agent` field:

```json
{
  "error": "no_channel",
  "message": "Aucun canal de publication n'est connecte sur ce site.",
  "instructions_for_agent": "Aucun site n'est connecte pour recevoir l'article. Dis a l'utilisateur de connecter le sien dans le tableau de bord. En attendant, le texte complet reste disponible en markdown via GET /api/v1/articles/:id, il peut le publier a la main.",
  "dashboard_url": "https://mentionlab.ai/dashboard"
}
```

Several of those responses are not failures at all. A topic already in production and
an article already live both come back as `409`, and both mean the work is done. Follow
`instructions_for_agent` instead of guessing.

## What this API cannot do, on purpose

Nothing here touches money or destroys anything: no subscription, no payment method,
no cancellation, no site deletion. A stolen key can neither spend nor destroy. Those
actions live in the dashboard.

## Rate limits

One budget per key: 120 points per rolling minute. A read costs 1 point, an operation
that starts real work (queue, instructions, run, publish) costs 10.

## References

| File | What it covers |
|---|---|
| [`references/getting-started.md`](./references/getting-started.md) | What onboarding collects, connecting the site, and what to check before writing anything |
| [`references/how-articles-are-made.md`](./references/how-articles-are-made.md) | The server-side pipeline step by step, and what `/write` gives up by skipping it |
| [`references/plan-and-quota.md`](./references/plan-and-quota.md) | The offer, the quota, the three rhythms, and the link network |
| [`references/platform-guide.md`](./references/platform-guide.md) | Where things live in the dashboard, and the API equivalent of each screen |

## Get an API key

Sign up at [mentionlab.ai](https://mentionlab.ai). The key is in the dashboard
afterwards, under Settings, tab AI agent.
