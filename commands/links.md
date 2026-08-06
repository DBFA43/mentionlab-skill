---
description: Links earned and given through the MentionLab network
argument-hint: (none)
allowed-tools: Bash, Read, Glob, Grep
---

Report on the link network.

MentionLab runs a network where participating sites link to each other from inside
relevant articles. Links are the single strongest signal in search, and the
hardest thing to get on your own.

Load the MentionLab skill and:

1. **Pull the state:** `GET /api/v1/sites/:site/links`.

   ```json
   {
     "optedIn": true,
     "receivedCount": 3,
     "givenCount": 5,
     "received": [
       { "fromDomain": "partner.com", "toUrl": "https://acme.com/blog/x", "anchor": "...", "date": 1756512000000 }
     ]
   }
   ```

2. **Read `optedIn` first.** If it is `false`, the site takes part in nothing:
   no links given, none received. Everything else in the response will be zero and
   that is the explanation. Tell the user the switch is on the Backlinks page in
   the dashboard. **There is no endpoint to flip it, deliberately:** one switch,
   one place, so nothing turns it back on behind the user's back.

3. **Then the two counts.** `givenCount` is links the site's own articles carry
   towards partners; `receivedCount` is links pointing back at it. The network
   works on reciprocity, so a site that gives nothing receives little. If
   `givenCount` is zero while `optedIn` is true, the cause is usually that few
   articles have been published yet, not a fault.

4. **List what came in.** For each entry in `received`: which domain links, which
   page of theirs it lands on, and when. That is the concrete value delivered.

5. **Set expectations honestly.** Links arrive as partner articles get written and
   published, not on demand. A new site sees its first ones after a few
   publication cycles. Never promise a number or a date.

**What this command cannot do:** request a link, choose a partner, or join and
leave the network. Placement is decided when partner articles are written, so
that links stay editorially natural rather than bought.
