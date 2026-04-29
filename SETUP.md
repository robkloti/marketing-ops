# Setup walkthrough

The full step-by-step. Plan ~45–60 minutes the first time.

---

## Prerequisites checklist

Before you start, confirm you have:

- [ ] **Claude Code account** on Pro, Max, Team, or Enterprise — [code.claude.com](https://code.claude.com)
- [ ] **GitHub account** — free tier is fine. You'll fork this repo as private.
- [ ] **Slack workspace** with permission to install the Slack MCP connector (or admin access to install it)
- [ ] **Gmail account** you're willing to let Claude draft from (it never sends — only drafts)
- [ ] **An analytics tool** with an MCP connector available — GA4, PostHog, or Plausible
- [ ] **Optional but recommended**: Stripe + your support tool (Intercom / Linear / Zendesk) for routine #4

If any of those are missing, the corresponding routine just won't fire — the others still work.

---

## Step 1: Fork the repo (2 min)

1. Click **Fork** at the top right of this repo
2. Set visibility to **Private** (this is your operational repo with internal data)
3. Clone locally if you want to edit context files in your editor of choice:
   ```bash
   git clone https://github.com/YOUR-USERNAME/marketing-ops.git
   cd marketing-ops
   ```

You can also edit everything directly in the GitHub web UI — the files are all markdown.

---

## Step 2: Connect MCPs to your Claude account (10 min)

Visit [claude.ai/settings/connectors](https://claude.ai/settings/connectors) (or whatever the current path is in your account). Connect each of these — once each, account-wide:

| Connector | Used by | Required? |
|---|---|---|
| **Slack** | All 5 routines | Yes |
| **Gmail** | Routines 3, 4 | Yes for those |
| **Google Calendar** | None of these routines | No — skip |
| **GitHub** | All routines (built-in) | Auto-connected when you attach the repo |
| **GA4 / PostHog / Plausible** | Routine 5 | Yes for routine 5 |
| **Stripe** | Routine 4 (optional) | Optional |
| **Intercom / Linear / Zendesk** | Routine 4 (optional) | At least one for routine 4 to be useful |

**Important:** the MCPs you connect at the account level are inherited by every new routine **by default**. You'll prune them per-routine in Step 4.

---

## Step 3: Fill in the context files (15 min)

Open each file in `context/` and fill in your real info. Don't skip this — empty context files = generic AI output.

### `context/brand-voice.md`
- Your tone in 3–5 adjectives
- 5 phrases you use often (your "yes" voice)
- 5 phrases you'd never use (your "no" voice)
- Optional: a paragraph of your existing writing the routines should match

### `context/icp.md`
- Who you sell to (role, company size, industry)
- Their #1 pain (in their words, not yours)
- 3–5 quotes you've actually heard from prospects
- What they say "yes" to and what they push back on

### `context/competitors.md`
- 3–5 competitors with: name, homepage URL, pricing page URL, ad library URL (if findable), primary social URL
- Use the table format already in the file

### `context/ideas.md`
- 10 starter content ideas — rough is fine
- Format each as `## Idea title` with `Status: queued`
- Don't worry about polish — the Content Drafter routine will turn rough ideas into posts

You can iterate on these files forever. The routines will just get better as the context gets sharper.

---

## Step 4: Create the 5 routines in Claude Code (20 min)

Visit [claude.ai/code/routines](https://claude.ai/code/routines).

For **each** routine in `prompts/01-` through `prompts/05-`:

1. Click **New routine**
2. **Name** — match the file (e.g., "Competitor Pulse")
3. **Instructions** — paste the entire prompt from the markdown file (the part inside the ```` ``` ```` code block)
4. **Replace placeholders** — every prompt has `[BRACKETED PLACEHOLDERS]` you must fill in (your domain, your outbound email addresses, your page URLs, etc.). Do this **inside the routine UI**, not in the repo file.
5. **Trigger** — set per the table:

   | Routine | Trigger | Schedule |
   |---|---|---|
   | 01 Competitor Pulse | Schedule → Weekly | Sunday 8 PM |
   | 02 Content Drafter | Schedule → Weekdays | 6:00 AM |
   | 03 Cold Email Triage | Schedule → Weekdays (or API) | 5:00 PM |
   | 04 Churn Watch | Schedule → Weekly | Friday 4 PM |
   | 05 CRO Digest | Schedule → Weekly | Monday 7 AM |

6. **Repository** — attach this `marketing-ops` repo
7. **Connectors** — uncheck connectors this routine doesn't need (see [README's Connector matrix](./README.md#connector-matrix))
8. **Permissions** — leave default (`claude/`-prefixed branches only)
9. Click **Create**

Repeat for all 5.

---

## Step 5: Verify (5 min)

For routine 02 (Content Drafter), don't wait until tomorrow morning — fire it manually:

1. Open the routine
2. Click **Run now** (or whatever the manual-fire button is)
3. Wait 1–3 minutes for the session to complete
4. Check Slack — you should see the LinkedIn post + video script DM
5. Check the GitHub repo — you should see a new branch `claude/draft-<today>` with a PR

If both happened, your setup works. The other 4 routines fire on their schedule from there.

---

## Troubleshooting

**Routine ran but nothing posted to Slack**
Check that the Slack connector is attached AND the routine has permission to post to the channel you specified. For private channels, you must invite the Slack connector to the channel first.

**Gmail draft never appeared**
Confirm the Gmail connector is attached. Some Workspace admins disable third-party app access by default.

**Routine fires but says "no ideas in backlog"**
Open `context/ideas.md` and verify there are entries with `Status: queued`. The Content Drafter only picks up `queued` items.

**Hit the daily run cap**
Pro = 5 runs/day. If your routines + ad-hoc work exceed that, you'll see runs queue up. Either upgrade to Max (15/day) or pause one of the daily routines.

**Routine cloned the repo but the context files are empty**
You filled them in but didn't commit + push. Run:
```bash
git add context/
git commit -m "fill in context"
git push
```

---

## Next steps

Once all 5 are humming:

- **Review every output for the first 2 weeks** — never go pure-autopilot until you've seen each routine produce 3–5 outputs that you'd have written yourself
- **Tighten the prompts** based on what's drifting — the prompts in this repo are starting points, not gospel
- **Add your own** — fork the pattern, write a 6th routine for something specific to your business (proposal follow-up, partnership outreach, podcast guest research, whatever)

Questions / issues / better prompts? Open a GitHub issue or PR.
