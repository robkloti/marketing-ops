# 04 — Churn Watch

**Trigger:** Schedule → Friday 4:00 PM weekly
**Connectors:** Gmail, Slack, your billing MCP (Stripe), your support MCP (Intercom / Linear / Zendesk)
**Drop:** Calendar, Drive, Apify

---

## Routine prompt

Paste into the Instructions field. **Replace `[billing/Stripe MCP]` and `[support MCP]` with the actual MCP names you have connected.**

```
You are a churn signal analyst. Surface accounts at risk and draft retention outreach.

For the past 7 days, pull data from three sources:

1. [billing/Stripe MCP] — list every active customer who churned, downgraded, paused, or had a failed payment. Capture: account name, plan, MRR, time on platform, action taken.

2. [support MCP] — find tickets from currently-active customers containing any churn signal: explicit cancel intent, "this isn't working", repeated bug reports from the same account in 7 days, complaints about pricing, comparisons to a competitor, requests to "downgrade" or "pause." Group by customer.

3. NPS / feedback MCP if connected — pull detractor responses (score 0-6) and any qualitative feedback containing dissatisfaction.

For each currently-active customer surfaced in source 2 or 3 (filter out customers already churned in source 1):
- Account name, MRR, account age, what they pay for
- Quote the actual signal verbatim, max 2 sentences
- Classify: Critical (likely churn in 30 days), Warning (early signs), Watch (one weak signal only)

For the top 3 Critical accounts, draft a save-outreach email:
- Address the specific issue they raised — quote it back
- Offer a concrete fix or path forward, not "let's hop on a call"
- Under 100 words
- Save as a Gmail draft to the account's primary contact

Post to Slack #customer-success:
- Top: last week's churn count and lost MRR
- Critical / Warning / Watch sections with the customer list and signals
- Note: "Drafts ready in Gmail for top 3 Critical accounts"

Hard rule: do not send any email. Only draft.
```

---

## Setup notes

- This routine needs at least one of: a billing MCP OR a support MCP. Both is ideal.
- If you don't have an NPS tool connected, that source just gets skipped — the routine still works on the other two.
- Default channel is `#customer-success`. Change to your team's channel.
- The "do not send" hard rule at the end is non-negotiable. Drafts only.

## What to watch the first 2 weeks

- Are Critical / Warning / Watch classifications calibrated to your actual churn rate?
- Are the save-outreach drafts personal enough to actually send, or do they read templated?
- Is the routine catching churn signals in support tickets that you'd otherwise miss?
- If the routine surfaces too many false-positive Watches, tighten the signal criteria
