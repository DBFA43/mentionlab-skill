# How an article is made

The steps between "queue this topic" and "here is a finished article", why each one
exists, and what you give up when you write the article yourself instead.

Read this when a user asks what they are paying for, why an article took twenty minutes,
why a topic they asked for was not written, or which of `/write` and `/queue` they
should be using.

---

## The pipeline `/queue` runs

Every article produced by MentionLab goes through the same steps, server-side. None of
them is optional, and none of them can run in this session: they need measured demand,
live search results and the site's own crawl, which is exactly what the subscription
pays for.

### 1. Discovery
Before anything is written, MentionLab builds a content plan: semantic expansion around
what the business sells, gaps against the competitors given at onboarding, real
questions people ask, and trends. Every candidate keyword is then measured, not
estimated.

### 2. Measured demand
Search volume comes from Google Ads, per keyword, for the site's market. A keyword under
a real monthly floor is dropped. This is why a topic a user "really wants" sometimes
never appears in the plan: nobody searches for it.

### 3. Live intent check
Before committing to a keyword, MentionLab looks at what search engines actually return
for it today. A keyword whose results are all product pages will not get a blog article,
whatever it looks like on paper. Writing an article against the wrong intent produces a
page that never ranks.

### 4. Anti-cannibalisation
The candidate is checked against the site's existing pages and its Search Console data.
If the site already covers that ground, the topic is dropped rather than written. Two
pages fighting for the same query is the most common self-inflicted SEO wound, and it is
invisible until traffic has already been lost.

Topics rejected here are removed quietly. They are not shown as options.

### 5. The competitive brief
This is where the article is actually designed:

- The pages that currently rank are parsed for real: their length, their structure,
  their formats, what they cover and what they miss.
- The target length is the competitors' median plus about ten percent. Not a number
  someone picked, and not a fixed word count.
- The outline, the sections and the formats are decided by what wins on that query,
  by majority rule, not by a house style.
- Figures are verified at this point, with sources. Those verified facts are the only
  numbers the writing step is allowed to use.

**This is why instructions that try to set the length or the structure lose.** An
instruction that names an angle, an audience or points to cover survives into the brief.
One that says "make it 800 words" is fighting the pages that already rank.

### 6. Writing
The article is written against that brief, in the site's language and tone, with
internal links placed inside paragraphs rather than in headings, and without ever naming
or linking a competitor from the list given at onboarding.

### 7. Review, which can block
A separate pass checks the article against its own brief. The verdict is `pass` or
`fail`, and it is visible in the API as `reviewVerdict`.

- `fail` sends the article back to be rewritten, once.
- If it fails again, it is reported rather than shipped.
- Nothing is published without `pass`.

### 8. Illustration
A cover image and up to two in-article visuals, generated for the piece. No
placeholders, ever.

The whole run takes roughly twenty minutes. `phase` in the API tells you where it is:
`briefing`, `writing`, `reviewing`, `illustrating`, then `ready`.

---

## The other path: you write it (`/write`)

You can also write the article here and hand it over finished. That is a first-class
path, not a workaround, and it is what `/write` does:

1. `GET /sites/:site/context` gives you the business, the voice, what they do not sell,
   and the competitors never to name.
2. `GET /sites/:site/internal-links?keyword=` gives you the site's own pages to link to,
   sorted by closeness to your topic.
3. You read what currently ranks with `WebSearch`, then you write, with the user's own
   tokens.
4. `POST /sites/:site/articles` stores it.
5. `POST /articles/:id/publish` pushes it through the same pipe as everything else.

Two things are true about that article and you must say both:

**It costs nothing against the monthly quota.** That quota pays for the pipeline above,
not for storing a text. `quotaUsed: false` in the response.

**It skipped every check in that pipeline**: measured volume, live intent, the
competitive brief and the length derived from it, the cannibalisation gate, the fact
verification, the blocking review. It comes back with `writtenBy: "agent"` and
`reviewVerdict: null`, and the dashboard shows it without a review badge.

So never present it as an article produced by MentionLab. Say once, plainly, what it is:
an article you wrote, published through their site. If the user wants the full treatment
on that topic, `/queue` is the command, and it draws on the quota.

One check does still apply, on both paths: an article that names or links a competitor
is refused with `409 competitor_link`. That is a product guarantee. Remove the mention
and the link, then resubmit.

---

## What this means for you, the agent

**On `/queue`, your leverage is upstream.** You cannot write better than the pipeline
because you do not have its inputs. You can, however, make it produce the right thing:

- Pick the topic that matters commercially, out of a plan of forty.
- Set an angle before queueing, so the brief is built around the case the user actually
  cares about.
- Read `rationale` and relay the reasoning, so the user understands the plan rather than
  just seeing a list of titles.
- Read `reviewReport` when quality comes up, instead of forming your own opinion of the
  text.

**On `/write`, your leverage is the reading.** Nothing checks your work, so the top 3
ranking pages are the only brief you get. Match their depth, then add what they all
miss. Skipping that step is what produces an article that sits at position 60.

**And two things you should never do:**

- Never loop on `queue` or `run` to force production. The daily cap exists to protect
  the quota and the cost per article. It will not yield, and the calls are rate limited.
- Never claim an article is published without the `publishedUrl` in hand.
