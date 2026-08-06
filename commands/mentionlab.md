---
description: MentionLab overview, account status, and the proper content process
argument-hint: (optional question)
allowed-tools: Bash, Read, Glob, Grep, WebFetch
---

Load the MentionLab skill (its `SKILL.md`, installed under `.claude/skills/mentionlab/`
or `~/.claude/skills/mentionlab/`) if it is not already active.

Then help the user with: `$ARGUMENTS`

If there is no specific question, do this:

1. Validate the API key with `GET /api/v1/me` and report, per site: domain, rhythm and
   `articlesPerMonth`, quota remaining in the current cycle, and whether a publishing
   channel is connected (`publication.channel`).
2. Show what is happening right now: `GET /api/v1/sites/:site/articles?limit=10`. Say
   how many are in production, how many are ready and waiting, how many are live.
3. Show the **proper process** from the skill's first-run section: account and
   onboarding, connect the site, let the first discovery finish, read the plan, steer,
   queue, publish.
4. List the available commands (`/plan`, `/write`, `/status`, `/article`, `/publish`,
   `/mentionlab-setup`) and ask which step they want to start with.

If the key is missing or invalid, relay the `instructions_for_agent` field from the
response and point the user to https://mentionlab.ai/dashboard, Settings, AI agent. Do
not retry until they confirm they have a new key.
