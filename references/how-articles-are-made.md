# How an article is made

The steps between "queue this topic" and "here is a finished article", why each one
exists, and why this skill has no endpoint to submit text written somewhere else.

Read this when a user asks what they are paying for, why an article took twenty minutes,
why a topic they asked for was not written, or whether they can just write it themselves
and push it.

---

## The pipeline

Every article goes through the same seven steps, server-side. None of them is optional
and none of them can run in this session.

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

## Why there is no submit endpoint

An article written in this session by an AI agent, however good, has skipped:

- the measured volume check
- the live intent check
- the cannibalisation gate against the site's own pages
- the competitive brief and the length derived from it
- the fact verification
- the blocking review

Accepting that text through the API would put it in the same list, with the same badge,
as pieces that went through all of it. The user would have no way to tell them apart,
and MentionLab would be selling a promise it no longer keeps.

So: if a user wants to write something themselves, that is entirely legitimate. Tell
them plainly what it skips, and let them publish it through their CMS directly. Do not
present it as a MentionLab article.

---

## What this means for you, the agent

**Your leverage is upstream, not downstream.** You cannot write better than the pipeline
because you do not have its inputs. You can, however, make it produce the right thing:

- Pick the topic that matters commercially, out of a plan of forty.
- Set an angle before queueing, so the brief is built around the case the user actually
  cares about.
- Read `rationale` and relay the reasoning, so the user understands the plan rather than
  just seeing a list of titles.
- Read `reviewReport` when quality comes up, instead of forming your own opinion of the
  text.

**And two things you should never do:**

- Never loop on `queue` or `run` to force production. The daily cap exists to protect
  the quota and the cost per article. It will not yield, and the calls are rate limited.
- Never claim an article is published without the `publishedUrl` in hand.
