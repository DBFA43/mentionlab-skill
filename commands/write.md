---
description: Write an article yourself and publish it through MentionLab - you write, MentionLab handles the plumbing
argument-hint: <keyword>
allowed-tools: Bash, Read, Write, Glob, Grep, WebFetch, WebSearch
---

Write and publish one article targeting: `$ARGUMENTS`

**You write this one.** MentionLab gives you the business context, the pages to link
to, and the publishing pipe. The words are yours, written here, with the user's own
tokens.

This costs the user nothing against their monthly quota. It also skips every check
MentionLab normally runs. Both facts matter, and step 7 tells you what to say.

If the user would rather have MentionLab research and write it, that is `/queue`.
Offer the choice once if it is not obvious which they want.

---

## 1. Business context, first, always

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/context" | jq .
```

Read all of it before writing a word:

- `businessDescription`, `coreServices`, `subServices`: what they actually sell.
- `excludedServices`: what they do NOT sell. Never imply they do.
- `targetAudience`, `geoZone`: who you are writing for, and where.
- `brandVoice`, `writingRules.specialInstructions`: how they sound.
- `language`: write in this language, whatever language the user speaks to you in.
- `uniqueSellingPoints`: what to lean on when the article touches their offer.
- **`competitors`: never name them, never link to them.** The server refuses articles
  that do, and it is right to.
- `writingRules.ctaLink`: where to point the closing call to action.

## 2. Pages to link to

```bash
curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/sites/$SITE/internal-links?keyword=$KEYWORD&limit=20" | jq .
```

Returns the site's own indexable pages, sorted by closeness to the keyword, with a
`recommended` count. Include roughly that many.

Place them inside substantive paragraphs, never in a heading and never in the intro
or the conclusion. Use descriptive anchor text, never "click here". Space them at
least two paragraphs apart. Use the exact URLs returned.

## 3. Check what already ranks before you write

You have `WebSearch` and `WebFetch`. Use them, because MentionLab will not do it for
you on this path:

- Search the keyword and read the top 3 results.
- Match their depth, then add something they all miss. An article that says what the
  first three already say has no reason to rank.
- Note their format. A "best X" query wants named options, not a how-to.

Do not skip this. It is the single biggest difference between an article that ranks
and one that sits at position 60.

## 4. Write it

- **Format follows intent.** Listicle for "best X" (name the actual options),
  comparison for "X vs Y", how-to for a literal procedure, explainer for "what is X".
- **Short intro**, two to four sentences, straight to the payoff. No "in today's
  world", no "when it comes to".
- **H2 for sections, H3 for subsections.** Markdown. One H1 is not needed; the title
  is a separate field.
- **Answer the question in the first sentence of each section.** That is the sentence
  AI engines lift when they quote a source.
- **Numbers need a named source.** If you cannot attribute a figure, leave it out.
  Do not write a statistic from memory.
- **No em dashes.** Plain hyphens.
- Vary sentence length, take a position, and cut anything that reads like filler.

## 5. Submit it

```bash
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --arg md "$(cat article.md)" '{
    keyword: "your target keyword",
    title: "The article title",
    meta_description: "140-155 characters",
    markdown: $md
  }')" \
  "https://mentionlab.ai/api/v1/sites/$SITE/articles" | jq .
```

Write the article to a file first and pass it with `jq -n --arg`, otherwise quoting
will corrupt long content.

**On a `competitor_link` refusal:** the article names or links one of the user's
competitors. Remove both the mention and the link, then resubmit. Do not argue with
it and do not look for a way around it.

## 6. Publish it

```bash
curl -s -X POST -H "Authorization: Bearer $MENTIONLAB_API_KEY" \
  "https://mentionlab.ai/api/v1/articles/$ID/publish" | jq .
```

Confirm with the live URL in hand. Never claim it is online without one.

## 7. Tell the user the truth about what they just got

The response carries `writtenBy: "agent"`, `reviewVerdict: null` and
`quotaUsed: false`. Say what that means, in one line, without dressing it up:

> This one was written here, so it did not go through MentionLab's competitive
> brief, live intent check, cannibalisation gate or blocking review. It also did not
> use any of your monthly quota.

Never present it as an article produced by MentionLab. It is not, and the dashboard
will not show it with a review verdict either.

If the user wants the full treatment on this topic, `/queue` is the command, and it
draws on their quota.
