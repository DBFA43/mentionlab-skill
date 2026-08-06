# Plan, quota, rhythm and the link network

How the monthly allowance works, what the three rhythms change, why an article did not
start, and how the link network fits in. Use this when a user asks "what do I get?",
"why is nothing being produced?", or "why only five articles this month?".

For current pricing, point users to https://mentionlab.ai rather than quoting a figure
from here. Plans change; this file describes the mechanics, which do not.

---

## The quota

One subscription, one monthly allowance of articles, per site.

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE" | jq .quota
```

```json
{
  "monthly": 30,
  "extraCredits": 0,
  "usedThisCycle": 6,
  "remaining": 24,
  "periodEnd": 1756598400000
}
```

- `monthly` is what the subscription includes.
- `extraCredits` is anything added on top.
- `usedThisCycle` resets at `periodEnd`, not on the first of the month.
- `remaining` is what is actually left. When it reaches zero, nothing new starts until
  renewal, and `POST /sites/:site/run` says so instead of failing.

**Check `remaining` before promising a user more articles.** A spent cycle is not a bug,
and telling them "nothing is running" without checking it is how an agent invents a
problem that does not exist.

---

## The three rhythms

The rhythm decides how the monthly allowance is spent. Same subscription, same price,
different shape of output.

| Rhythm | `articlesPerMonth` | What the engine optimises for |
|---|---|---|
| `volume` | the full quota | Covering ground. Long tail included. |
| `premium` | up to 8 | Depth. Harder keywords, more substantial pieces. |
| `backlinks` | up to 5 | Formats whose natural treatment attracts links. |

Read it with `GET /api/v1/sites/:site` (`rhythm`, `articlesPerMonth`). The user changes
it in the dashboard, Settings, Generation. It is not settable through this API: it
reshapes the whole content plan, and that is a decision the human takes on screen.

**This is the first thing to check when someone says they are not getting enough
articles.** Eight deep pieces a month is not a fault, it is a choice they made at
onboarding and can change in two clicks.

The rhythm also steers discovery, not just the count. On `premium`, the engine aims at
the top of the queue and stops surfacing low-volume long tail. On `backlinks`, it
favours topics whose natural treatment calls for a link.

---

## Why an article did not start

`POST /sites/:site/run` and `queue` both return `started: false` in perfectly normal
situations. In order of likelihood:

1. **The day's slot is taken.** MentionLab caps how many articles begin per day. It
   protects the quota from being burned in a single afternoon, and it keeps the cost per
   article sane. The topic is not lost: it goes at the next slot.
2. **The quota is spent** for this cycle. Nothing new until `periodEnd`.
3. **The topic reserve is refilling.** Discovery runs on its own schedule; when the plan
   empties, the engine refills it before producing again.
4. **Trial limits.** A trial site produces a bounded number of articles on fixed days.

None of these is an error, and none of them yields to retrying. **Never loop on `run` or
`queue`.** The calls are rate limited (10 points each, 120 per minute), and looping only
gets a `429`.

---

## The link network

MentionLab runs a network where participating sites link to each other from within
relevant articles. It has **its own switch, on its own page** in the dashboard, and it
is on by default for a new site.

Two things to be clear about with users:

- Choosing the `backlinks` rhythm does **not** turn the network on, and does not turn it
  off. The rhythm decides what gets written; the switch decides whether the site takes
  part. One switch, one place. Choosing the `backlinks` rhythm while the network is off
  produces link-shaped articles that earn nothing, and the dashboard warns about exactly
  that.
- The network is not exposed through this API. There is no endpoint to read partners, to
  request links, or to toggle participation.

---

## What the API deliberately cannot do

No subscription, no payment method, no plan change, no cancellation, no site deletion,
no settings change. A stolen key can neither spend money nor destroy anything.

Every one of those lives in the dashboard. When a user asks for one, say so and send
them there rather than looking for a workaround.
