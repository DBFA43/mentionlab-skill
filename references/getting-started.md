# Getting started with MentionLab

What MentionLab learns about a business during onboarding, why each answer matters, and
what to check before any article is produced. Read this when a user has just signed up,
or when the output does not look like their business: nine times out of ten, the cause
is here.

Onboarding lives at https://mentionlab.ai and runs once per site. The first thing it
asks for is the site address, then MentionLab crawls the site and pre-fills most of what
follows. Everything stays editable afterwards in the dashboard, under Settings.

---

## The seven steps

### 1. Language
The language every article is written in. It is not guessed from the domain: a French
company selling to Germany writes in German. Read it back through `GET /api/v1/me`
(`language`).

### 2. Business profile
What the business actually sells, to whom, and what it does not sell. This is the single
most important answer in the whole onboarding. It decides which topics are considered
relevant and which are quietly dropped, so a thin profile produces a plan full of
technically-correct, commercially-useless topics.

If a user complains that the topics are off, come back here first.

### 3. Competitors
The businesses MentionLab must never name, link to, or quote in an article. Not
"competitors it should beat": competitors it should not mention at all. Getting this
list right protects the user from advertising a rival inside their own blog.

### 4. Brand
Tone, calls to action, and how hard the product is pushed. This is presentation, not
strategy: it changes how an article reads, never which article gets written.

### 5. Rhythm
How the monthly plan is spent. Three choices, same price:

| Rhythm | Articles per month | Use it when |
|---|---|---|
| `volume` | the full quota | Covering broad ground, a young site with everything to write |
| `premium` | up to 8 | Fewer, deeper pieces aimed at harder keywords |
| `backlinks` | up to 5 | Formats built to earn links |

Read it back with `GET /api/v1/sites/:site` (`rhythm` and `articlesPerMonth`). It is the
first thing to check when a user says "I am not getting enough articles": they may have
chosen depth over volume and forgotten.

The link network has its own switch, on its own page. Choosing the `backlinks` rhythm
does not turn it on, and does not turn it off. One switch, one place.

### 6. How they heard about us
Marketing only. Nothing downstream depends on it.

### 7. Payment
Production starts after this step. Before it, the site exists but the engine does not
run.

---

## The connection that matters

MentionLab publishes to WordPress, Shopify, Webflow, Framer, PrestaShop, or any webhook.
**One site, one channel.** Connecting a second one does not double the publishing, it
replaces the first.

Check it before promising a user anything will go live:

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE" | jq .publication
```

```json
{ "channel": "wordpress", "auto": true }
```

- `channel: "none"` means articles will be produced and will sit in the dashboard with
  nowhere to go. The user connects their site in the dashboard; there is no endpoint for
  it here, deliberately.
- `auto: true` means finished articles publish by themselves after their review window.
  Check this before offering to publish anything by hand.

---

## What happens right after onboarding

1. MentionLab crawls the site to learn what pages already exist. This feeds the
   cannibalisation gate, so an article never competes with a page the site already has.
2. It builds the first content plan: real keywords, measured monthly volume, verified
   intent, scored and ranked.
3. The first article starts on its own. Nobody has to ask for it.

Until step 2 finishes, `GET /api/v1/sites/:site/ideas` is empty. That is not a bug and
it is not a reason to invent topics in the chat. Say the discovery is still running.

---

## Reading the setup through the API

```bash
# Language, rhythm, quota, publishing channel, per site
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  https://mentionlab.ai/api/v1/me | jq .

# One site, plus how many topics and articles it holds
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE" | jq .
```

Everything above is **read-only from here**. Changing the business profile, the
competitor list, the brand or the rhythm is done in the dashboard, under Settings. That
is a deliberate limit: those answers steer every future article, and a stolen API key
should not be able to quietly repoint a client's whole content strategy.
