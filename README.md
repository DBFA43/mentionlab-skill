# MentionLab skill

Drive [MentionLab](https://mentionlab.ai) from Claude Code, Cursor or Codex.

```bash
npx skills add mentionlab/seo-agent
export MENTIONLAB_API_KEY=ml_live_...
```

The key is in your MentionLab settings, under **AI agent**.

## What it does

MentionLab researches, writes, reviews, illustrates and publishes SEO and GEO
blog articles for your website, on its own schedule. This skill lets you drive
it from your editor:

| Command | What it does |
|---|---|
| `/mentionlab` | Status of your site: quota, what is running, what is ready |
| `/sujets` | Your content plan, with the measured search volume of each topic |
| `/rediger <topic>` | Start an article on a topic |
| `/etat` | What is being written right now |
| `/article <title>` | Read a finished article |
| `/publier <title>` | Publish a finished article to your site |

## What it does not do

**It does not write the articles.** That runs on MentionLab's servers, and
that is the point: measured search volume, live SERP intent check, a brief
built from the pages that currently rank, a cannibalisation gate against your
existing pages, facts verified before writing, and a review that can block
publication. None of that fits in a prompt, and none of it runs on your machine
or on your tokens.

So this skill picks the topic, follows the run, reads the result and publishes
it. It has no endpoint to submit text written somewhere else.

It also cannot touch billing, your subscription or your sites. Those live in
the dashboard.

## API

Everything the skill does goes through `https://mentionlab.ai/api/v1` with an
`Authorization: Bearer` header. The endpoints are documented in
[`SKILL.md`](./SKILL.md) if you want to script against them directly.

## Commands not showing up?

Copy `commands/*.md` into your project's `.claude/commands/` folder.
