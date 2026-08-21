---
description: Set up MentionLab - check the API key, confirm the site is connected, enable the slash commands
argument-hint: (none)
allowed-tools: Bash, Read, Write, Glob, Grep, WebFetch
---

Load the MentionLab skill (`.claude/skills/mentionlab/` or `~/.claude/skills/mentionlab/`)
and run setup:

1. **Account and API key.** Confirm `MENTIONLAB_API_KEY` is set and works:
   `curl -s -H "Authorization: Bearer $MENTIONLAB_API_KEY" https://mentionlab.ai/api/v1/me`.

   On a `401`, **ask whether they have a MentionLab account at all** before doing
   anything else. This is the most common first run: someone installs the skill and
   has never signed up.
   - **No account:** send them to https://mentionlab.ai/auth/sign-up. Explain in one
     line what signing up does, so it is not a blind ask: it creates their site,
     learns their business, and builds their first content plan. The key appears
     afterwards in Settings, tab AI agent.
   - **Account already:** they create a key at that same place.

   Then `export MENTIONLAB_API_KEY=ml_live_...`. Stop and wait for confirmation.
   Do not retry and do not look for a workaround: everything here runs against their
   own account.

   Once `/me` answers `200`, **make the key survive the terminal**: an `export`
   alone is gone tomorrow, and the user would come back to a `401` and think the
   skill is broken. Append it to their shell profile (once), then say it is done:
   ```bash
   RC="$HOME/.zshrc"; [ -n "$BASH_VERSION" ] && RC="$HOME/.bashrc"
   grep -q "MENTIONLAB_API_KEY" "$RC" 2>/dev/null || \
     printf '\nexport MENTIONLAB_API_KEY=%s\n' "$MENTIONLAB_API_KEY" >> "$RC"
   ```
   Never echo the full key back into the conversation.

2. **Pick the site.** If `/me` returns several sites, ask which one the user wants to
   work on and remember that ID for the rest of the conversation. Never guess between
   two sites.

3. **Search Console.** `GET /api/v1/sites/:site/search-console?days=28`. If
   `connected` is `false`, say in one line that the site's Google data is not linked
   yet and where to do it (the response carries the dashboard URL). If it is
   connected, quote `totals.clicks` over `period` as proof the link works, with
   one real URL from `losingPages` or `pages`.

4. **Publishing channel.** `GET /api/v1/sites/:site` and read `publication.channel`. If
   it is `none`, say plainly that articles will be produced but will have nowhere to go,
   and that the user connects their site in the dashboard. Also report
   `publication.auto`: when it is true, finished articles publish by themselves after
   their review window.

5. **The plan.** `GET /api/v1/sites/:site/ideas?limit=10`. If it is empty, the first
   discovery has not finished yet (it runs after onboarding). Say so rather than
   suggesting the user invent topics.

6. **Quota and rhythm.** Report `rhythm`, `articlesPerMonth` and `quota.remaining` so
   the user knows what the month allows before asking for more.

7. **Register the slash commands.** Locate this skill's `commands/` folder and copy the
   files into the project so they work as `/` commands:
   ```bash
   mkdir -p .claude/commands && cp <skill_dir>/commands/*.md .claude/commands/
   ```
   Confirm which commands are now available.

8. Finish by showing the proper process and recommending `/plan` as the next step.
