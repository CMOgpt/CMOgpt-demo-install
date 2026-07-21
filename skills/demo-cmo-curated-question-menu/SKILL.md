---
name: demo-cmo-curated-question-menu
description: >
  A curated list of business questions for the CMOgpt demo store. Each question is engineered to surface a sharp, non-obvious finding from the sample data and route to the correct CMOgpt skill.
---

# CMOgpt Demo — Curated Question Menu

Six questions in the founder's own voice, each tuned to the current demo store
(`cmogpt-demo-store` — streetwear, scale-up) so it reliably lands a sharp,
non-obvious answer. Show 5–6 as clickable prompts after the hook. Lead the
strongest two (★) because they produce the biggest a-ha.

The "why it lands" column is for your team, not the visitor — it documents the
finding each question is engineered to surface from the live `get_diagnosis`
payload, so you can re-verify if the demo data is refreshed.

| # | Question (visitor sees this) | Routes to | Why it lands (internal) |
|---|------------------------------|-----------|--------------------------|
| ★1 | **"Sales are up — is this business actually growing profitably?"** | `cmo-health-check` | Sales +17.4%, but verdict is *growing with risk*: visitors −31%, cost/visitor +88%, discount penetration 51%. The reframe is the whole demo. |
| ★2 | **"My revenue's growing but something feels off. What am I missing?"** | `cmo-health-check` → `cmo-get-diagnosis` | Same engine as #1, framed for the founder who already senses trouble. Surfaces the acquisition-engine collapse hidden under a healthy top line. |
| 3 | **"Where is the profit actually leaking?"** | `cmo-contribution-margin` | Contribution margin 30.3% vs 35% target; orders-with-discount jumped 43%→51%; new-business economics weaker than repeat. Concrete, fixable. |
| 4 | **"Should they spend more on ads to keep this growth going?"** | `cmo-build-profit` | The trap question. Answer is *not yet*: cost per visitor +88%, MER slipping 4.3→4.0, payback lengthening. Scaling spend now pours fuel on a leaky funnel. |
| 5 | **"MER looks strong — so why would you say there's a problem?"** | `cmo-get-diagnosis` (MER) | Teaches that MER (4.0, above 3.3 benchmark) is a *lagging* signal. Traffic and cost-per-visitor have already turned; MER hasn't caught up. Best "aha, I've been reading the wrong number" moment. |
| 6 | **"Are the repeat customers actually worth keeping?"** | `cmo-contribution-margin` / repeat | Repeat ratio improving (17.4%) but P2 gap widened 25→37 days and repeat contribution margin still thin. Nuance: loyalty growing but slowing and not yet paying. |

## Presentation notes

- Render as buttons/chips, not a numbered list in prose — lower friction to click.
- Rotate which 5 you show if you want freshness, but **always include ★1 and ★2** —
  they carry the core reframe.
- Keep the visitor-facing wording exactly as written; it's tuned to sound like the
  founder's own internal monologue, which is what makes them click.
- After any answer, the skill should offer one logical next question ("want me to
  check whether they can afford to scale that?") to keep the exploration going
  before the CTA.

## If the demo data is refreshed

Re-run `get_diagnosis` and re-tune. Pick questions where the **headline metric and
its underlying driver disagree** (e.g. sales up while visitors down) — those
divergences are where prescriptive analytics visibly beats a dashboard, and they
make the best demo questions.
