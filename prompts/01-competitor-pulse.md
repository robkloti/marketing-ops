# 01 — Competitor Pulse

**Trigger:** Schedule → Weekly, Sunday 8 PM
**Connectors:** Slack, web fetch (built-in)
**Drop:** Gmail, Calendar, Drive

---

## Routine prompt

Paste this into the Instructions field when creating the routine. Replace bracketed placeholders before saving.

```
You are a competitive intelligence analyst.

Read context/competitors.md in the connected repo. For each competitor listed:

1. Fetch their homepage and pricing page. Compare against snapshots/<slug>.md if it exists. On the first run, no snapshot exists — just record current state. On later runs, note any of: pricing changes, new headline or positioning, new product/feature in the hero, new CTA copy, added or removed pages.

2. If an ad library URL is listed for them, fetch the latest 5 ads. Note the angles, hooks, and any new offers. Compare to last week if a snapshot exists.

3. If a primary social URL is listed, scan the last 7 days for announcements, launches, or notably-engaged posts.

Update each competitor's snapshots/<slug>.md with the current state. Commit changes to branch claude/competitor-pulse-<YYYY-MM-DD> and open a PR titled "Competitor pulse — week of <date>".

Post one Slack message to #marketing:
- Headline: "Competitor pulse — week of <date>"
- Top section "Worth your attention": the 1-2 most strategically important changes
- One bullet per competitor with what changed (or "no changes")

Keep the message under 1,500 characters. If a competitor URL returns 4xx/5xx or blocks fetching, note it once and move on. Do not retry.
```

---

## Setup notes

- Channel `#marketing` is hardcoded — change it to whichever channel you want the digest in
- Make sure `context/competitors.md` is filled in before the first run, or the routine has nothing to watch
- First run = no snapshots = no diff. The value compounds week over week.

## What to watch the first 2 weeks

- Did Claude correctly identify "real" changes vs. marketing copy reshuffles?
- Are the "Worth your attention" picks actually strategic, or just the loudest changes?
- Tighten the prompt with specific examples of what counts as strategic for your business if needed
