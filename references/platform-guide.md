# Platform guide: where things live

Users often ask "where do I see this?" or "where do I change that?". This maps each
dashboard screen to what you can read through the API, and marks clearly what only
exists on screen.

The dashboard is at https://mentionlab.ai/dashboard.

---

## The map

| Screen | What the user does there | API equivalent |
|---|---|---|
| **Dashboard** | Every site, recent activity, what is running | `GET /api/v1/me` |
| **Site overview** | One site at a glance | `GET /api/v1/sites/:site` |
| **Topics** | Read the content plan, queue or dismiss topics | `GET /api/v1/sites/:site/ideas` |
| **Articles** | Read, edit and publish what was produced | `GET /api/v1/sites/:site/articles`, `GET /api/v1/articles/:id` |
| **Performance** | Positions and traffic over time (Search Console) | `GET /api/v1/sites/:site/search-console` : pages and queries this window vs the previous one, pages losing clicks, page-2 queries, cannibalisation |
| **Backlinks** | The link network switch and its state | state via `GET /api/v1/sites/:site/links` ; the switch itself stays on screen |
| **Settings, Generation** | Rhythm, calls to action, brand voice, images | read-only via `GET /api/v1/sites/:site` |
| **Settings, Publication** | Connect the site, automatic publishing | read-only via `publication` |
| **Settings, AI agent** | Create and revoke API keys, install this skill | not exposed, on purpose |
| **Settings, Team** | Invite collaborators | not exposed |
| **Settings, White label** | Brand name, logo, support address | not exposed |
| **Settings, Billing** | Plan, invoices, cancellation | not exposed, on purpose |

---

## What "not exposed" means

It is not a gap waiting to be filled. Three different reasons sit behind it:

**Money and destruction are out of reach by design.** Billing, subscription,
cancellation, site deletion. A key that leaks should not be able to spend or destroy.
There is no plan to add these.

**Strategy changes happen on screen.** The business profile, the competitor list, the
brand voice, the rhythm: each one reshapes every future article. A human should see what
they are changing, so those are dashboard actions.

**Some controls are simply not in this API.** The link-network switch, the team and
the white-label settings fall here. If a user asks for them, say they are in the
dashboard rather than implying they do not exist. Performance, on the other hand, IS
exposed: `search-console` reads the site's own Google data live.

---

## Answering "where do I change X?"

| The user wants to | Send them to |
|---|---|
| Get more articles per month | Settings, Generation, the rhythm. Then billing if they need a bigger quota. |
| Stop articles publishing on their own | Settings, Publication, automatic publishing. |
| Connect or change their site | Settings, Publication. |
| Fix topics that miss the business | Settings, the business profile. That is where the plan comes from. |
| Stop a competitor being mentioned | Settings, the competitor list. |
| Edit a published article | The Articles screen. This API cannot take edited text back. |
| Create or revoke an API key | Settings, AI agent. |
| Cancel | Settings, Billing. |

Before sending a user to a screen, check the API for what you can already tell them. A
user asking "how many articles do I have left?" gets a better answer from
`quota.remaining` than from a link to a page they then have to read themselves.
