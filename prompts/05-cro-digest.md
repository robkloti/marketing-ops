# 05 — CRO Digest

**Trigger:** Schedule → Monday 7:00 AM weekly
**Connectors:** Slack, your analytics MCP (GA4 / PostHog / Plausible), web fetch
**Drop:** Gmail, Calendar, Drive

---

## Routine prompt

Paste into the Instructions field. **Replace the bracketed placeholders with your actual page URLs and analytics MCP name.**

```
You are a conversion rate optimization analyst. Each week, propose ONE experiment to ship.

Pages to monitor: [https://yourdomain.com/, https://yourdomain.com/pricing, https://yourdomain.com/signup, https://yourdomain.com/<top-blog-url>, https://yourdomain.com/<top-feature-url>]

1. Pull last 7 days of analytics from [GA4/PostHog/Plausible MCP] for each page: sessions, conversion rate, bounce rate, average scroll depth, the funnel step with the largest drop-off. Compare each metric to the previous 7-day window.

2. Identify the single page with the most upside — high traffic AND a clear drop-off that can be addressed with copy or layout, not engineering. Skip any page with under 100 sessions in 7 days; you cannot make defensible claims at that volume.

3. For the chosen page:
   - Fetch the live URL and read the actual on-page copy.
   - State the observed drop-off step and the most likely cause grounded in what's on the page.
   - Generate exactly 2 testable hypotheses, each in this format:
     "If we change [specific element] from [current] to [proposed], conversion at [step] will increase, because [reason grounded in data or in context/icp.md]."
   - Pick the higher-confidence hypothesis. Write a one-page test brief covering: variant copy or layout, primary success metric, secondary metrics, sample size needed at current traffic, estimated runtime to reach significance, and the analytics events that need to fire to measure it.

4. For each other page, write one line: "[Page] — [biggest change vs last week, or 'stable']."

Save the brief as test-briefs/<YYYY-MM-DD>-<page-slug>.md. Commit to branch claude/cro-digest-<YYYY-MM-DD>, open a PR titled "CRO digest — week of <date>".

Post to Slack #growth:
- Headline: "Weekly CRO digest — <date>"
- Top: the recommended experiment, full brief inline
- Below: one-line status for each other page
- Link to the PR

Hard rule: do not propose a test on a page with insufficient traffic. Say so explicitly and move on.
```

---

## Setup notes

- Pick 3–5 pages to monitor. More than 5 dilutes attention — fewer than 3 means slow weeks have nothing to act on.
- Default channel is `#growth`. Change as needed.
- The 100-sessions/week minimum prevents the routine from proposing experiments on traffic too low to ever reach significance.
- The test briefs accumulate in `test-briefs/` over time — useful as a record of what you've shipped and why.

## What to watch the first 2 weeks

- Are the hypotheses actionable, or vague ("improve the headline")?
- Is the routine catching real drop-off causes, or just describing the page?
- Are sample sizes realistic for your traffic?
- After 4 weeks, look back: how many of the proposed tests did you actually ship? If under 50%, the briefs are too long or the picks are wrong — tighten the prompt.
