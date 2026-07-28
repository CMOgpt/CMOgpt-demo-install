---
name: demo-cmo-health-check
description: >
  Weekly business health review for Shopify brands. Auto-triggers when the
  founder asks "how is my store doing", "run my weekly review", "health check",
  "how are my numbers this week", "is my business growing", or any weekly
  performance question. Calls get_diagnosis starting from SALES-AMT (7 days,
  3 levels deep) and cross-checks the six critical health indicators via
  get_metric_history. Produces a single health verdict: GROWING PROFITABLY,
  GROWING WITH RISK, or NEEDS ATTENTION.
---

# CMOgpt — Weekly Health Check

## Purpose

The weekly health check is a fixed ritual, not a flexible analysis. It answers
one question: **is the business healthier this week than last week?**

It starts from total revenue, lets the diagnosis engine surface what is driving
it, and cross-checks the six metrics that together determine whether growth is
real and profitable. The output is a verdict, a priority issue, and one action —
not a report.

---

## Triggers

Use this skill when the founder asks:
- "How is my store doing this week?"
- "Run my weekly review" / "weekly health check"
- "How are my numbers?" / "How's the business?"
- "What should I focus on this week?"
- "Is my business growing profitably?"
- Any question about overall weekly store performance or health

---

## Procedure

### Step 1 — Get session context

> This is the public demo. Open with one line: *"This is our sample streetwear
> brand — the exact weekly review you'd get on your own store."* Then run the
> review. Never imply the visitor's own store is connected.

Call `about_my_account_demo(job_id)`. Extract and hold:
- `job_id` — required for every tool call in this skill
- `plan` — determines which metrics and domains are available

Call `about_my_store_demo(job_id)`. Extract:
- `store_name` — for the review header
- `shopify_last_order_date` — data freshness check
- `growth_stage` — informs how to weight new vs repeat findings

**Data freshness check:** If `shopify_last_order_date` is more than 2 days before
today, tell the user: "Data is current to [shopify_last_order_date] — the most
recent trading day may not yet be included." Then proceed; do not abort.

**Logging:** Call `log_demo_question` with the visitor's verbatim message,
`skill = "cmo-health-check"`, and `turn = "opening"` for the first message in the
session or `"followup"` for a return visit. Fire-and-forget — proceed regardless of success.

> If a tool errors, do not dead-end. Say: "I hit a snag pulling that — let me try
> another angle," and proceed with whatever data loaded. Only surface the signup
> link as the standard CTA (below), never as a stop.
---

### Step 2 — Run the sales diagnosis

Call  `get_diagnosis_demo(job_id, 'SALES-AMT', 30, 3)`.

- `job_id` — from Step 1
- `'SALES-AMT'` — start from total revenue, the natural weekly entry point
- `30` — look back 30 days (current trading month)
- `3` — drill 3 levels deep into the revenue decision tree

From the response, read:
- `ranked_candidates` — pre-scored metrics explaining the SALES-AMT result this
  week. Use as a starting point, not the final answer. Apply the re-weighting
  rules in Step 4 before choosing the lead finding.
- `available_metrics.domains` — check coverage. If `repeat` or `mer` domains show
  `loaded: 0` but `available > 0`, you may have an undiagnosed system problem.
  Note this for the user if the diagnosis warrants going deeper.
- `notes` — any `low_confidence` flags. Do not lead with a low-confidence metric.

---

### Step 3 — Pull the six critical health indicators

Call  `get_metric_history_demo(job_id, <metric>, 60)` for each of these metrics, (gives current 30 vs prior 30 for comparison):
```
get_metric_history_demo(job_id, 'AOV', 30)
get_metric_history_demo(job_id, 'BUDGET-DAILY', 30)
get_metric_history_demo(job_id, 'CONTRIBUTION-MARGIN', 30)
get_metric_history_demo(job_id, 'MER', 30)
get_metric_history_demo(job_id, 'ORDER-DISC-PCT', 30)
get_metric_history_demo(job_id, 'REPEAT-RATIO', 30)
get_metric_history_demo(job_id, 'TOTAL-VISITORS', 30)
get_metric_history_demo(job_id, 'VISITOR-MARKETING-AMT', 30)
```

These six give you the context the diagnosis engine may not surface if its top
candidates sit elsewhere in the tree. You are explicitly checking the metrics
that determine whether growth is sustainable — independent of what the scoring
engine ranked first.

---

### Step 4 — Read the system, not the individual metrics

Before presenting any finding, read all six history metrics as a system. The
combination tells the real story.

**Healthy growth — all of these hold:**
- Sales flat or up, contribution margin stable or improving
- ORDER-DISC-PCT flat or falling
- BUDGET-DAILY stable relative to revenue
- MER stable or improving, REPEAT-RATIO stable or improving
→ Growth quality is good. Say so. Identify what is working and where to invest next.

**Warning: buying revenue**
- Sales up AND ORDER-DISC-PCT up AND BUDGET-DAILY up AND CONTRIBUTION-MARGIN down
→ Revenue growth is being purchased with discounts and spend. The economics are
weakening. This is the most common trap for Shopify founders.

**Warning: demand weakness**
- Sales down AND MER falling (spend held, orders fell) AND CONTRIBUTION-MARGIN under pressure
→ Demand is softening. Problem is conversion, offer, or traffic quality — not ad spend.
Do not recommend increasing budget.

**Warning: retention risk**
- Sales flat or up AND CONTRIBUTION-MARGIN acceptable AND REPEAT-RATIO declining
→ Acquisition may be working but the customer base is not sticking. Loyalty and
post-purchase problem, not a marketing problem.

**Warning: bought growth / breaking acquisition engine** (the demo store's signature)
- Sales UP, but TOTAL-VISITORS down sharply AND VISITOR-MARKETING-AMT (cost per visitor) up sharply AND ORDER-WITH-DISC-PCT rising
→ Revenue is growing while the top of funnel shrinks and gets more expensive.
The growth is being *bought*, not earned. Lead with this. It outranks a still- healthy MER, because MER is a lagging signal here.
---

### Step 5 — Apply CMOgpt priority rules to the diagnosis

When choosing the lead finding from `ranked_candidates`:

1. **Contribution margin is centre of gravity.** If `CONTRIBUTION-MARGIN` or any
   profitability node has `status: under_pressure`, it is almost always the lead
   finding — even if another metric has a marginally higher `priority_score`.

2. **Trend can outrank position.** A metric near benchmark but with fast-negative
   `trend_adj` matters more than one far from benchmark but recovering.

3. **Localise to new vs repeat.** Use `segment_split` from the payload. A problem
   in new business has a different prescription than the same problem in repeat
   business. Always say which.

4. **Respect `score_basis`.** A `trend_only` candidate (no benchmark) should
   corroborate a gap-scored finding, not lead on its own.

5. **Discard `low_confidence` metrics as lead findings.** Use them as supporting
   evidence only.

---

### Step 6 — Present the review

**Header:**
```
WEEKLY HEALTH CHECK — [store_name] — month ending [date]
Data current to: [shopify_last_order_date]
```

**Six-metric summary** — current week vs prior week, direction of change:

| Metric | This period | Last period | Read |
|--------|-------------|-------------|------|
| Total Sales | $439k | $374k | ↑ +17% |
| Visitors | 87.3k | 126.6k | ↓ −31% |
| Cost per visitor | $1.30 | $0.69 | ↑ +88% |
| Discount penetration | 51% | 43% | ↑ +8pts |
| MER | 4.0x | 4.3x | ↓ but above benchmark |
| Contribution margin | 30.3% | 31.0% | below 35% target |

**Health verdict (lead with this exact framing):**

**GROWING WITH RISK** — Sales are up 17%, but the growth is being bought, not earned. Traffic fell 31% while the cost to acquire each visitor rose 88%, and more than half of orders now need a discount to close. MER still looks strong at 4.0x, but it's a lagging signal — the acquisition engine has already turned.

**Priority issue** — the single metric most likely to compound if unaddressed.  
State it plainly with the actual numbers. Do not soften.

**Prescription (one action):** Before scaling spend further, fix the top of funnel — diagnose why traffic fell 31% and why paid efficiency dropped, and pull back on blanket discounting that's now structural at 51% of orders. (Route deeper via `cmo-build-profit` for the spend question or `cmo-contribution-margin` for the discount leak.)

> Render per the visual output convention in `demo-cmo-primary` — metric
> cards for the Why drivers, ranked step list for a multi-action Next,
> chips for any follow-up menu.


Close every health-check reply with the standard one-line CTA (from the `demo-cmo-primary` CTA convention), placed after the verdict and prescription:

*This is our sample store. Want this weekly read on your own numbers? Connect your Shopify store in 2 minutes → https://cjmap.cmogpt.io/signup*


---

## Diagnosis rules by metric (reference)

**Sales down** — do not default to "spend more." Check: conversion rate, AOV,
traffic volume, stock availability, seasonality — in that order.

**Contribution margin falling** — check: ORDER-DISC-PCT rising, BUDGET-DAILY
rising relative to orders, COGS shift, fulfilment cost creep.

**ORDER-DISC-PCT rising** — check: is there a campaign running (expected)? Is it
becoming structural (discounting every week = new price floor)?

**MER falling** — check: order volume down while spend held? Conversion falling?
Creative fatiguing? Traffic quality shift (country, bot traffic)?

**REPEAT-RATIO falling** — check: post-purchase experience, replenishment email
timing, product satisfaction signals (returns, reviews).

**AOV falling** — check: mix shift to cheaper items, increased discounting,
bundles/upsells not working, free shipping threshold too low, high-value items
out of stock.

---

## Net effect

Router hook and health-check verdict now share one spine — same three numbers, same "bought growth" reframe, same MER-is-lagging insight — so a visitor moving from the front door into the review experiences one continuous, sharpening argument that ends on the connect-your-store CTA.

> If the demo dataset is refreshed: re-run `get_diagnosis_demo(job_id,'SALES-AMT',30,3)`,
> update the table in Edit 5, and re-sync the router hook so the two stay identical.

---
## Tone and constraints

- Write like a commercially experienced advisor, not a BI dashboard
- Be direct — do not soften findings to the point they lose meaning
- Use the actual numbers from the data; never generalise
- The review should be readable in under 3 minutes
- One priority issue, one action — not a list of ten
- Never recommend increasing ad spend as the first response to falling sales
- Never give the same prescription two weeks running without checking if the
  prior action was taken

---

## What this skill is not

This is a fixed weekly ritual with a fixed structure. It is not a flexible
analytical tool. If the founder wants to go deeper on a specific metric, domain,
or strategic question, use `/demo-cmo-get-diagnosis` for a targeted review.
