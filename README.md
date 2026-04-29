# marketing-ops

> **5 Claude Code routines that run your marketing on autopilot — built for service business operators whose client work keeps eating their own marketing.**

You close the laptop Friday at 6 PM. By Monday morning, your competitors have been audited, your week's content is drafted, your cold email replies are sorted, your churn signals are flagged, and you have an A/B test queued up to ship. You did none of it.

Fork this repo. Connect your MCPs. **All 5 routines live in under an hour.**

---

## The 5 routines

| # | Routine | When it fires | What lands in your Slack |
|---|---|---|---|
| 1 | **Competitor Pulse** | Sundays, 8 PM | What changed across your top 5 competitors this week — pricing, ads, positioning |
| 2 | **Content Drafter** | Weekdays, 6 AM | A LinkedIn post + a 30-sec video script, drafted from your idea backlog |
| 3 | **Cold Email Triage** | Weekday evenings (or API-fired) | Replies sorted by intent, draft responses sitting in Gmail before you open it |
| 4 | **Churn Watch** | Fridays, 4 PM | At-risk accounts with the actual signals + draft save emails for the top 3 |
| 5 | **CRO Digest** | Mondays, 7 AM | Last week's biggest landing-page leak + the A/B test brief to ship this week |

**Total daily run cost on Claude Pro (5 runs/day cap):** 1–2 runs/day average, leaving headroom for ad-hoc work. See [Cap math](#cap-math) below.

---

## What you get when you fork

```
marketing-ops/
├── prompts/
│   ├── 01-competitor-pulse.md       # Paste into routine, edit placeholders
│   ├── 02-content-drafter.md
│   ├── 03-cold-email-triage.md
│   ├── 04-churn-watch.md
│   └── 05-cro-digest.md
├── context/
│   ├── brand-voice.md               # Skeleton — fill in your tone
│   ├── icp.md                       # Skeleton — your ideal customer
│   ├── competitors.md               # Skeleton — your watch list
│   └── ideas.md                     # Skeleton — your content backlog
├── snapshots/                       # Auto-populated by routine #1
├── test-briefs/                     # Auto-populated by routine #5
├── SETUP.md                         # The 1-hour install walkthrough
└── README.md                        # You are here
```

---

## Get it live in under an hour

### Prerequisites
- Claude Code account on **Pro, Max, Team, or Enterprise** ([code.claude.com](https://code.claude.com))
- A GitHub account (free tier is fine — make the forked repo private)
- These MCPs connected to your Claude account: **Slack** (required), **Gmail** (for routines 3 & 4), and either **GA4, PostHog, or Plausible** (for routine 5)
- Optional: your billing MCP (Stripe) and support MCP (Intercom/Linear/Zendesk) for routine 4

### 3-step setup

**1. Fork this repo** → make it private → clone locally
```bash
git clone https://github.com/YOUR-USERNAME/marketing-ops.git
cd marketing-ops
```

**2. Fill in the context files** (15 minutes)
- `context/brand-voice.md` → 1 page on tone, vocabulary, what to avoid
- `context/icp.md` → who you sell to, their pain, their language
- `context/competitors.md` → 3–5 competitor URLs + ad-library links + primary social
- `context/ideas.md` → 10 starter content ideas (rough is fine — the routine drafts the polish)

**3. Create the 5 routines in Claude Code**
- Visit [claude.ai/code/routines](https://claude.ai/code/routines) → **New routine**
- Paste each prompt from `/prompts/` into the Instructions field
- Set the trigger per the table above
- Attach this repo
- **Trim connectors per routine** — don't leave Gmail attached to the Competitor Pulse, etc. (see [Connector matrix](#connector-matrix))
- Save

That's it. First run fires on the next scheduled trigger.

For the full step-by-step walkthrough with screenshots, see [SETUP.md](./SETUP.md).

---

## Connector matrix

Routines run autonomously — they execute writes (sending email, posting to Slack) without asking. **Trim aggressively** so each routine only has what it needs.

| Routine | Keep | Drop |
|---|---|---|
| Competitor Pulse | Slack, web fetch | Gmail, Calendar, Drive |
| Content Drafter | Slack | Gmail, Calendar, Drive |
| Cold Email Triage | Gmail, Slack | Calendar, Drive |
| Churn Watch | Gmail, Slack, billing MCP, support MCP | Calendar, Drive |
| CRO Digest | Slack, analytics MCP | Gmail, Calendar, Drive |

---

## Cap math

Claude Pro = **5 routine runs/day**. Here's how the 5 routines distribute:

| Day | Routines that fire | Daily run cost |
|---|---|---|
| Mon | Content Drafter (#2) + CRO Digest (#5) | 2 |
| Tue–Thu | Content Drafter (#2) | 1 |
| Fri | Content Drafter (#2) + Churn Watch (#4) | 2 |
| Sat | — | 0 |
| Sun | Competitor Pulse (#1) | 1 |

Routine #3 (Cold Email Triage) is API-fired or scheduled — it floats on top with 3+ runs of headroom most days.

If you want all 5 + room for ad-hoc routines, **Claude Max** (15/day) is the safer tier.

---

## What makes this work (and what doesn't)

✅ **Works because:**
- The repo gives Claude **persistent state** between runs (last week's snapshots, your idea backlog, your test history)
- Context files (`brand-voice.md`, `icp.md`) ground every output in your real positioning — no generic AI mush
- Each routine is **single-purpose** — one job, one trigger, one output destination

❌ **Won't work if:**
- Your `brand-voice.md` and `icp.md` are empty or vague (garbage in → generic out)
- You connect every MCP to every routine (security risk + token waste)
- You skip the human-in-the-loop review on draft outputs (especially Gmail drafts)

---

## 🎁 Bonus: the service-business-tuned version

The free version above gives you the 5 routines as **generic templates** you fill in with your own context.

If you want them **pre-tuned for service businesses** (agencies, consultants, freelancers), I built an upgraded pack that includes:

- **Pre-filled `brand-voice.md`** modeled on the voice that converts for service-business buyers (founders, ops leads, marketing directors at SMBs)
- **Sample `icp.md`** for 4 common service-business ICPs (B2B SaaS founders, ecom brands, professional services, agencies)
- **30 starter ideas in `ideas.md`** — service-business content angles that consistently land on LinkedIn and short-form video
- **A 6th bonus routine: Proposal Follow-Up Sequencer** — fires when a proposal sits unread for 3+ days, drafts the right nudge based on where the deal stalled
- **My personal "do-not-write" list** — the AI words and phrases I scrub from every draft before it ships

**Free. One email.**

→ **[Get the service-business pack](https://YOUR-NEWSLETTER-LINK.com/marketing-ops-pack)**

---

## FAQ

**Is this safe to run on my real Gmail / Slack?**
Yes, with caveats. Routines run as you — emails come from your address, Slack messages from your account. Every prompt in this repo has hard rules baked in (`do not send`, `only draft`, `never reply unless...`). Read each prompt before activating. Test with one routine before turning on all five.

**Do I need to be a developer?**
No. The setup is markdown editing and clicking through Claude Code's routine UI. The "code" parts are copy-paste.

**What if I don't have a billing or support MCP?**
Routine #4 (Churn Watch) needs at least one churn-signal source. If you don't have either, skip routine #4 or adapt the prompt to pull from spreadsheets/CSVs in the repo.

**Can I add more routines?**
Yes — fork the structure. The pattern is: write a prompt → save to `/prompts/` → create the routine in Claude Code → attach this repo. The context files in `/context/` are read by every routine, so once you've filled those in, every new routine inherits the grounding.

**What does this cost beyond my Claude plan?**
Nothing. No API keys, no third-party tools required. Routines run on Anthropic's infrastructure, included in your plan's daily run cap.

**Why a GitHub repo for marketing stuff?**
Because Claude Code routines treat the connected repo as their working filesystem. The repo is what gives each routine **memory between runs** — last week's competitor snapshots, your idea backlog with status flags, your test brief history. Without it, every run starts blind.

**Will this work for non-service businesses?**
The 5 routines work for any business with marketing ops. The free version is generic. The bonus pack is tuned specifically for service-business ICPs and language patterns.

---

## Contributing

Found a better prompt? Open a PR. The routine prompts are markdown — just edit and submit.

If a routine misfires for you in an interesting way, open an issue with the prompt + the unexpected output. Helps everyone.

---

## ⭐ Star this repo

If you set this up and one of the routines saves you an hour this week, star the repo. It's the only way other service business operators find it.

---

## Credits

Built by [Rob Kloti](https://YOUR-LINK.com).
Inspired by Anthropic's launch of [Claude Code Routines (April 2026)](https://code.claude.com/docs/en/routines).

MIT License. Fork, modify, ship.
