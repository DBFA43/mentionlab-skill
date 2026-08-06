---
description: Set up MentionLab - check the API key, confirm the site is connected, enable the slash commands
argument-hint: (none)
allowed-tools: Bash, Read, Write, Glob, Grep, WebFetch
---

Load the MentionLab skill (`.claude/skills/mentionlab/` or `~/.claude/skills/mentionlab/`)
and run setup:

1. **API key.** Confirm `MENTIONLAB_API_KEY` is set and works:
   `curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" https://mentionlab.ai/api/v1/me`.
   If it is missing or invalid, tell the user to create one at
   https://mentionlab.ai/dashboard, Settings, tab AI agent, then export it. Stop there.

2. **Pick the site.** If `/me` returns several sites, ask which one the user wants to
   work on and remember that ID for the rest of the conversation. Never guess between
   two sites.

3. **Publishing channel.** `GET /api/v1/sites/:site` and read `publication.channel`. If
   it is `none`, say plainly that articles will be produced but will have nowhere to go,
   and that the user connects their site in the dashboard. Also report
   `publication.auto`: when it is true, finished articles publish by themselves after
   their review window.

4. **The plan.** `GET /api/v1/sites/:site/ideas?limit=10`. If it is empty, the first
   discovery has not finished yet (it runs after onboarding). Say so rather than
   suggesting the user invent topics.

5. **Quota and rhythm.** Report `rhythm`, `articlesPerMonth` and `quota.remaining` so
   the user knows what the month allows before asking for more.

6. **Register the slash commands.** Locate this skill's `commands/` folder and copy the
   files into the project so they work as `/` commands:
   ```bash
   mkdir -p .claude/commands && cp <skill_dir>/commands/*.md .claude/commands/
   ```
   Confirm which commands are now available.

7. Finish by showing the proper process and recommending `/plan` as the next step.
