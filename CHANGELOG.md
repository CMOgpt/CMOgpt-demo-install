# CMOgpt Demo — Changelog

All notable changes to the **CMOgpt Demo** plugin are documented here.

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
