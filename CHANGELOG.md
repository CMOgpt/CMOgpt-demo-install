# CMOgpt Demo — Changelog

All notable changes to the **CMOgpt Demo** plugin are documented here.

---

## [1.46] — 2026-08-07

### demo-cmo-primary

- Replaced the plain-text-first "Visual output convention" with a `cmo-card`
  fenced-JSON block as the primary output (headline/state, 2-4 metric pills,
  `doThis`, `goDeeper` chips with `label`/`prompt`) — the demo frontend
  (cjmap.cmogpt.io) now renders this directly as a visual insight card,
  with clickable "Go deeper" chips that re-send their `prompt`
- Dropped the old "Secondary output: HTML card" section (`ui://`/MCP Apps
  gated variant) — superseded by the `cmo-card` block, which this app
  renders natively
- Kept a plain-text fallback template for the rare case the model can't
  produce valid JSON for the card

### App (cjmap.cmogpt.io frontend)

- Added `InsightCard` component and registered the ` ```cmo-card ` fenced
  block in the assistant markdown renderer (`message-bubble.tsx`,
  `insight-card.tsx`), following the same convention already used for
  ` ```chart ` and ` ```mermaid `
- "Go deeper" chips call back into the chat's `onSend`, so clicking one
  sends its `prompt` as the founder's next message
- Reset button now also sends the `"connect demo store"` trigger message
  automatically after clearing history, instead of leaving an empty chat

### Manifest

- Bumped `version` to `1.46`

## [1.45] — 2026-08-07

### demo-cmo-primary

- Rewrote "Visual output convention": replaced the host-rendered-card
  approach with a plain-text-first output contract (headline + 2-4 metric
  lines + mandatory "Do this" line + "Go deeper" questions + CTA), since
  most hosts (native chat, Claude Code) don't render custom HTML cards
- Added an HTML card as a secondary/optional output, gated to hosts
  confirmed to render it (own demo site, verified MCP Apps `ui://` binding)
  — never the default, never on Claude Code
- Added a "bad example" block showing the rejected report-style shape

### demo-cmo-router

- Renumbered steps (0-7): split connector check (Step 0) from a new Step 1
  reset-trigger override for the "connect demo store" public-demo reset
  phrase, which forces `is_first_session = true` for the turn regardless of
  the real account state
- Step 3 (bootstrap sequence) now spells out the full first-session flow —
  welcome line, store orientation from `target_customer`, launch
  `get_diagnosis_demo('SALES-AMT', 7, 3)`, present insight, one next action,
  3-4 closing options — and applies uniformly whether triggered by a genuine
  first session or the reset trigger
- Step 4 (returning founder) now only runs when `is_first_session = false`

### Manifest

- Bumped `version` to `1.45`

## [1.44] — 2026-08-06

### demo-cmo-primary

- Merged the standalone "Output skill (demo build only)" section into "Visual
  output convention" — added a concise/mobile-first/icons-lead-over-words line
  directly under the visual-card guidance instead of repeating it in a
  separate section

### demo-cmo-router

- Step 1 (Check connection status): `about_my_account_demo` extraction now
  also captures `is_first_session`, needed by the Step 3 returning-vs-first-
  time-founder branching added in 1.43

### Manifest

- Bumped `version` to `1.44`

## [1.43] — 2026-08-06

### demo-cmo-primary

- Added "How to expand into other topics" section: after any reply that surfaces a
  finding, close with exactly one next-step suggestion grounded in an unexplored
  metric or domain, without repeating a domain already offered and declined
- Output skill: replies may now use emoji (in addition to icons/symbols) to reduce
  text length

### demo-cmo-router

- Step 3 (Greet and orient): replaced the two static greeting examples with explicit
  branching on `is_first_session` (from `about_my_account_demo`) — returning founders
  get a short open-ended offer; first-time founders get an immediate, no-permission-
  asking flow (welcome → store orientation from `target_customer` → `get_diagnosis_demo`
  run → insight → benchmark/target assessment → next action → 3–4 anchored next-step
  options)

### Manifest

- Bumped `version` to `1.43`

## [1.42] — 2026-08-05

### Token optimization (client-requested)

- `demo-cmo-primary` — trimmed stray blank lines around frontmatter
- `demo-cmo-router` — trimmed stray blank line; fixed stale skill-name references
  (`demo-cmo-diagnose-metrics` → `demo-cmo-get-diagnosis`,
  `demo-cmo-diagnose-contribution-margin` → `demo-cmo-contribution-margin`,
  `demo-cmo-optimize-marketing-budget` → `demo-cmo-adjust-marketing-spend`,
  `demo-cmo-measure-customer-ltv` → `demo-cmo-analyze-ltv`) in the "do not use this
  skill if" list and Step 4 routing table; fixed `about_my_account-demo` /
  `about_my_store-demo` (hyphen) → `about_my_account_demo` / `about_my_store_demo`
  (underscore) in Steps 1–2, matching the real tool names

### demo-cmo-primary

- Added "Purpose of CMOgpt-demo" section clarifying the demo's goal: showcase Claude's
  reasoning over CMOgpt's structured metrics, build the founder's "aha moment" on sample
  data, and progressively guide discovery across marketing topics grounded in the metrics
  being explored
- Added "Output skill (demo build only)" section: replies should stay concise, use
  icons/symbols to reduce text length, and be optimized for mobile

### Manifest

- Bumped `version` to `1.42`

---

## [1.41] — 2026-08-03

### Bug fixes — tool-name drift against the live demo SP (declarations vs skills out of sync)

- `plugin.json` — renamed declared tools to match the real demo SP: `update_marketing_spend_demo` →
  `upsert_marketing_spend_demo`, `update_target_demo` → `upsert_target_demo`,
  `list_channel_demo` → `get_marketing_channels_demo`
- `demo-cmo-primary` — corrected `get_ltv_segment_demo` (singular) → `get_ltv_segments_demo`
  (plural, matches `plugin.json` and the live SP)
- `demo-cmo-adjust-marketing-spend`, `demo-cmo-set-marketing-budget` — updated all tool-call
  references to the corrected names above; removed stale "Implementer note" blocks claiming
  `get_marketing_channels_demo` did not yet exist on the demo MCP server (it does)
- `demo-cmo-update-marketing-spend-business-target` — updated tool-call references to
  `upsert_marketing_spend_demo` / `upsert_target_demo`

## [1.4] — 2026-07-25

### Merged forward from plugin-prod (had not been synced in a long time)

The demo SP is now a duplicate of prod's in the DB, so demo's tool params and skill
content need to track prod's 1:1 (with `_demo` tool-name suffixes and the demo-specific
sample-store framing layered on top). This release closes the gap — see
`plugin-prod/CHANGELOG.md` [1.4] for the underlying content fixes this was merged from.

### Skills — new (5 skills demo never had)

- `demo-cmo-analyze-cohort` — acquisition-cohort profitability tracking
- `demo-cmo-analyze-customer-profitability` — RFM segmentation / LTV concept anchor
- `demo-cmo-analyze-ltv` — contribution LTV:CAC and payback playbook
- `demo-cmo-inspect-customer` — single-customer profitability drill-down
- `demo-cmo-update-marketing-spend-business-target` — marketing spend and target
  update reference

Each adapted to demo conventions: `_demo` tool suffixes, `log_demo_question` logging,
sample-store framing, and the standard connect-your-store CTA.

### Bug fixes — tool calls missing the `_demo` suffix (would have failed live)

- `demo-cmo-explain-marketing-advertising` — `get_metric_history`/`get_marketing_budget`
  called without the `_demo` suffix
- `demo-cmo-contribution-margin` — three instances of bare `get_diagnosis()`
- `demo-cmo-health-check` — bare `get_metric_history(...)` and `get_diagnosis(...)`
- `demo-cmo-router` — bare `get_diagnosis` in the hook-recompute note
- `demo-cmo-set-marketing-budget` — broken reference `/cmo-adjust-marketing-budget`
  (not a real skill name) → `/cmo-adjust-marketing-spend`
- `demo-cmo-list-recent-orders` — stale heading `# cmo-recent-orders` →
  `# demo-cmo-list-recent-orders`; param name `as_of_date` → `last_order_date`
  (matches the shared DB schema)

### Param naming reconciled to match the shared DB schema

- `marketing_amt` → `marketing_spend`, `metrics_name`/`metrics_value` →
  `target_name`/`target_value` across `demo-cmo-adjust-marketing-spend`,
  `demo-cmo-set-marketing-budget`, `demo-cmo-primary`
- `focus_metric`/`focus_domain` → `metrics_code` in `demo-cmo-get-diagnosis`,
  `demo-cmo-build-profit`
- `demo-cmo-primary`'s tool catalog normalized (inconsistent casing like
  `get_LTV_distribution_demo`/`list_LTV_customers_demo` lower-cased; `get_ltv_segment_demo`
  → `get_ltv_segments_demo`); added the `skill_name`-required governance section mirrored
  from `cmo-primary`; added `get_business_domain_demo`, previously undeclared

### Manifest

- `plugin.json` — added 7 previously-missing tool declarations:
  `get_business_domain_demo`, `get_cohort_analysis_demo`, `get_customer_profitability_demo`,
  `get_ltv_distribution_demo`, `get_ltv_segments_demo`, `get_trading_week_demo`,
  `list_ltv_customers_demo`
- Corrected `update_marketing_spend_demo`/`update_target_demo` descriptions to
  `marketing_spend`/`target_name`/`target_value`
- Added the 6 new skills to `skills[]`; verified `skills[]` matches the `skills/` folder
  exactly (18 skills total)
- Extended `capabilities.useCases` to cover cohort analysis, customer-profitability
  concepts, LTV/payback, single-customer inspection, and spend/target updates
- Bumped `version` to `1.4` to align with `plugin-prod` and `plugin-debug`

### Skills — new

- `demo-cmo-version` — reports the installed plugin version, build, and release date, so
  it's possible to tell which build is active when multiple plugin versions may be
  installed. Content matches `plugin-prod`'s `cmo-version` except `Environment : Demo`

### Visual output convention (demo host cards/chips)

- `demo-cmo-primary` — added a "Visual output convention" section: Why-drivers render as
  metric cards (2-4 max, colored by state not category), multi-action Next renders as a
  ranked step list, menus/follow-ups render as chips — never restated as prose
- Cross-referenced from `demo-cmo-adjust-marketing-spend`, `demo-cmo-analyze-cohort`,
  `demo-cmo-analyze-customer-profitability`, `demo-cmo-analyze-ltv`, `demo-cmo-build-profit`,
  `demo-cmo-get-diagnosis`, `demo-cmo-health-check`, `demo-cmo-set-marketing-budget`
- Fixed `demo-cmo-analyze-customer-profitability`: convention note was placed after the
  CTA line, which broke the "CTA is always the final line" rule — moved above the CTA to
  match the other skills

---

## [1.1] — 2026-07-07

### Tools — new (write access)

- `update_marketing_spend_demo` — writes a new daily marketing spend for a channel over a date range on the demo store
- `update_target_demo` — writes a new founder-set target for a metric on the demo store
- `list_channel_demo` — returns the demo store's active marketing channels and their `platform_code` values (resolves the channel for the two write tools above)

These tools were already referenced by `demo-cmo-adjust-marketing-spend`,
`demo-cmo-set-marketing-budget`, and `demo-cmo-primary` but were missing from
`plugin.json`'s `tools[]` — added here to bring the manifest in line with
what the skills actually call.

### Manifest

- `plugin.json` — added the three tools above to `tools[]`; changed `capabilities.dataAccess` from `read-only` to `read-write`; updated `useCases` and `dataHandling` to describe founder-confirmed write actions
- Bumped `version` to `1.1`

---

## [1.0] — 2026-06-24

### First public release — Plugin Directory submission

- Complete plugin submitted to Claude Plugin Directory
- All 12 skills production-ready and fully documented
- `plugin.json` fully declared: tools, skills, capabilities, branding, URLs
- `README.md` added
- No authentication required — demo connects automatically

---

## [0.12] — 2026-06-24

### plugin.json

- Added `tagline`, `category`, `tags`, `privacyPolicyUrl`, `documentationUrl`, `supportUrl`
- Expanded `author` block with `email` and `url`
- Added full `server` configuration block
- Declared all 10 MCP tools with descriptions and `readOnlyHint: true`
- Added complete `skills` array (12 skills)
- Added `capabilities` block: `dataAccess`, `useCases`, `dataHandling`
- Added `branding` block with `logoUrl` and `faviconUrl`

### .mcp.json

- Removed deprecated `type: "http"` field from server config

### Skills — tool name migration

All skill files updated: tool calls renamed from generic names (e.g. `about_my_store`, `get_diagnosis`) to `_demo`-suffixed names (e.g. `about_my_store_demo`, `get_diagnosis_demo`) to correctly target the demo MCP server. Affected skills:
`demo-cmo-adjust-marketing-spend`, `demo-cmo-build-profit`, `demo-cmo-contribution-margin`, `demo-cmo-explain-marketing-advertising`, `demo-cmo-get-diagnosis`, `demo-cmo-health-check`, `demo-cmo-list-recent-orders`, `demo-cmo-primary`, `demo-cmo-router`, `demo-cmo-set-marketing-budget`

### demo-cmo-primary (updated)

- Added `job_id` guidance: leave undefined — resolved at query time by the demo server
- Added fixed date range context: data spans 2026-02-01 to 2026-04-30, `last_trading_date = 2026-04-30`
- Added CTA convention section for the public demo build

### demo-cmo-health-check (updated)

- Lookback window changed from 7 days to 30 days
- Added `TOTAL-VISITORS` and `VISITOR-MARKETING-AMT` to the six critical health indicators
- Added "bought growth / breaking acquisition engine" pattern to Step 4 system read
- Output format changed from plain text table to markdown table
- Added demo framing: sample store disclaimer on session open
- Added standard CTA at end of every health-check reply

### demo-cmo-router (rewritten)

- Rewritten for demo-first flow: sample-store framing, hook delivery, curated question menu
- Removed connector-setup flow (not applicable in demo)
- Added prescriptive a-ha hook based on the current demo store's signature finding
- Added Step 3: present curated question menu after the hook
- Added CTA on every reply

### demo-cmo-list-recent-orders (updated)

- Tool call updated from `sp_claude_list_recent_orders_v1.0(as_of_date)` to `list_recent_orders_demo(job_id)`
- Fixed copy error: "do not show all 20 columns" corrected to "do not show all 200 columns"

### New skill: demo-cmo-curated-question-menu

- Six engineered questions in the founder's voice, each tuned to surface a sharp, non-obvious finding from the demo store data
- Includes routing table and internal "why it lands" notes for team reference
- Designed for rendering as clickable chips/buttons, not prose list

---

## [0.11] — 2026-06-11

### MCP server

- Server now correctly identifies as `CMOgpt Demo` (previously reported as `CMOgpt-connector`)

---

## [0.10] — 2026-06-10

### Initial release

**MCP Server**
- Server name: `CMOgpt Demo`
- Endpoint: `https://connector.cmogpt.io/mcp-demo`
- Authentication: none — runs with a fixed demo account; no Bearer token required

**Tools**
- `get_metrics` — list available metrics across all five domains (SALES, PROFITABILITY, REPEAT-BUSINESS, MARKETING, LTV)
- `get_metrics_manifest` — full metric catalog for a given domain
- `get_metric_detail` — detailed definition and context for a single metric
- `get_metric_history` — historical data points for a metric over a configurable look-back window
- `get_diagnosis` — profitability and performance diagnosis, optionally focused on a nominated metric code
- `get_marketing_budget` — daily marketing budget data for the demo store
- `get_benchmarks` — industry benchmark values for each metric
- `get_my_targets` — user-defined targets for the demo store's KPIs
- `about_my_store` — store context: category, target customers, age, size, growth stage, `shopify_last_order_date`
- `about_my_account` — CMOgpt account summary for the demo account
- `debug_sql` — ad-hoc SQL execution against the demo dataset

**Skills**
- `cmo-primary` — establishes CMOgpt's default reasoning framework, the seven-metric hierarchy, and the What / Why / What-next output format; loaded at session start
- `cmo-health-check` — weekly business health review across all five domains
- `cmo-get-diagnosis` — structured diagnosis flow starting from contribution margin
- `cmo-contribution-margin` — deep-dive into contribution margin drivers and threats
- `cmo-build-profit` — prescriptive playbook for improving contribution margin from current baseline

**Notes**
- This plugin is intended for evaluation and demonstration purposes only
- Data reflects a sample Shopify store; no real merchant data is used
- To connect a live store, install the **CMOgpt Connector** plugin instead
