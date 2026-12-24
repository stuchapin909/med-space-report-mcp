# The Med Space Report — Remote MCP Server & Agent Plugin

[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-0f766e)](https://themedspacereport.com/mcp/)
[![Auth](https://img.shields.io/badge/Auth-None%20(Read--Only)-2563eb)](https://themedspacereport.com/mcp/)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate.svg)](LICENSE)

Free, read-only healthcare commercial real estate calculators, a 10-point informational lease review checklist, and plain-English medical, dental, veterinary, and optometry lease guides covering **Seattle and North Puget Sound** (North King, Snohomish, Skagit, and Whatcom Counties), Washington State.

Published by **[The Med Space Report](https://themedspacereport.com/)** · Edited by **[Stuart Chapin](https://www.stuartchapin.net/)**

---

## Live Endpoint

| Field | Value |
| :--- | :--- |
| **Endpoint URL** | `https://themedspacereport.com/mcp/` *(include trailing slash)* |
| **Transport** | Streamable HTTP (stateless, JSON-RPC 2.0) |
| **Authentication** | None (public, read-only) |
| **Interactive Checklist** | `https://themedspacereport.com/tools/healthcare-lease-review-checklist/` |
| **Server Card** | `https://themedspacereport.com/.well-known/mcp/server-card.json` |
| **Agent Skills Index** | `https://themedspacereport.com/.well-known/agent-skills/index.json` |
| **ARD Manifest** | `https://themedspacereport.com/.well-known/ard.json` |
| **API Catalog (RFC 9727)** | `https://themedspacereport.com/.well-known/api-catalog` |
| **AI Docs (`llms.txt`)** | `https://themedspacereport.com/llms.txt` |
| **Full Corpus (`llms-full.txt`)** | `https://themedspacereport.com/llms-full.txt` |
| **Privacy Policy** | `https://themedspacereport.com/privacy-policy/` |
| **Terms of Use** | `https://themedspacereport.com/terms/` |

---

## Interactive MCP Apps (`ui://` Resources)

Tools return rich plain-text fallback **and** declare interactive MCP App views (`text/html;profile=mcp-app`) that render directly inside Claude, ChatGPT, Microsoft 365 Copilot, and other MCP Apps hosts:

| Resource URI | Linked Tool | What It Renders |
| :--- | :--- | :--- |
| `ui://the-med-space-report/lease-vs-purchase.html` | `calculate_lease_vs_purchase` | Live 10-year Lease vs. Purchase break-even chart (inline SVG) with interactive sliders for SF, base rent, purchase price, down payment, loan rate, and build-out cost. |
| `ui://the-med-space-report/lease-checklist.html` | `get_healthcare_lease_checklist` | Interactive 10-point Healthcare Lease Review Checklist with specialty/deal-type filters, progress checkboxes, and expandable asks/fallbacks. Zero uploads or text boxes. |

## Guided MCP Prompts

| Prompt | Purpose |
| :--- | :--- |
| `review_clinic_lease` | Pulls the 10-point checklist and runs a local, non-`"Pass"` informational lease review. |
| `lease_vs_buy_analysis` | Runs `calculate_lease_vs_purchase`, `calculate_medical_buildout_ti_gap`, and `calculate_building_capex_reserve` together. |
| `compare_clinic_lease_offer` | Models true lease cost and TI gap against North Puget Sound market benchmarks. |

## Tools (8 Read-Only Tools)

Every tool explicitly sets `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and `openWorldHint: false`.

| Tool | Purpose |
| :--- | :--- |
| `calculate_lease_vs_purchase` | Compare 10-year clinic lease vs. purchase cost, TI cash, loan paydown, appreciation, and break-even year. |
| `calculate_true_lease_cost` | Model load factor, annual base rent bumps, CAM/NNN creep, free rent credits, and out-of-pocket TI gap. |
| `calculate_medical_buildout_ti_gap` | Estimate hard construction, soft costs, contingency, equipment/IT, and financed monthly gap payment. |
| `calculate_medical_nnn_investment` | Stress-test headline medical NNN cap rates against non-reimbursed roof, HVAC, and paving reserves, DSCR, and IRR. |
| `calculate_building_capex_reserve` | Convert remaining useful life on roof, rooftop HVAC, and paving into an annual $/SF reserve and 5/10-year forecast. |
| `get_healthcare_lease_checklist` | Fetch the informational 10-point business-terms lease checklist (filter-only — **zero lease text is ever sent to our servers**). |
| `search_healthcare_real_estate_guides` | Search live published Seattle & North Puget Sound healthcare real estate guides. |
| `get_healthcare_real_estate_guide` | Retrieve full published text, metadata, and canonical URL for a guide by slug. |

> **Privacy note:** `get_healthcare_lease_checklist` accepts only `specialty`, `deal_type`, and `topic` filters. Your AI assistant applies the rubric locally inside your own chat — zero confidential lease text is ever uploaded to or stored by The Med Space Report.

## Hosted Agent Skills

Discovered at `https://themedspacereport.com/.well-known/agent-skills/index.json` (with SHA-256 digests):
- `healthcare-lease-review`
- `clinic-lease-vs-buy`
- `north-puget-sound-benchmarks`

---

## Quick Connect

### ChatGPT Plugins / Custom MCP Server
1. Open **ChatGPT Plugins** (`https://chatgpt.com/plugins`).
2. Select **+** → **Add custom MCP server**.
3. Set URL to `https://themedspacereport.com/mcp/`, Transport to **Streamable HTTP**, and Authentication to **None**.

### Codex Marketplace
```bash
codex plugin marketplace add stuchapin909/med-space-report-mcp
```

### Cursor / VS Code / Generic MCP Client (`mcp.json`)
```json
{
  "mcpServers": {
    "the-med-space-report": {
      "type": "streamable-http",
      "url": "https://themedspacereport.com/mcp/"
    }
  }
}
```

### Claude Custom Connector
Add `https://themedspacereport.com/mcp/` as a remote MCP server with no authentication.

---

## Smoke Test

```bash
curl -sS https://themedspacereport.com/mcp/ \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Example Prompts

- *"Using The Med Space Report’s healthcare lease checklist for a dental practice acquisition, flag any High-Risk Business Terms or Needs Clarification items in the lease excerpt below, quote exact wording, include the Business-Point Ask and Realistic Fallback, and list what isn’t covered in this excerpt."*
- *"Compare leasing vs. buying a 3,500 SF dental clinic at $34/SF NNN ($12 CAM) vs. purchasing for $1.85M with 15% down at 6.5%."*
- *"What is the true 10-year cost of a 2,800 USF medical lease with a 15% load factor, $36/RSF base rent, 3% bumps, and $12/RSF CAM?"*
- *"Estimate my out-of-pocket TI gap for a 3,000 SF dental build-out at $275/SF hard cost with $65/SF landlord TI."*
- *"Search The Med Space Report for guides on HVAC and roof traps in medical NNN leases."*

---

## Disclaimer

This repository contains public MCP discovery metadata, registry manifests, and an Agent Plugins 1.0 wrapper pointing to the live endpoint hosted on [The Med Space Report](https://themedspacereport.com/). All calculator outputs, checklist items, and guide content are informational commercial business-terms reference only and do not constitute legal, tax, or investment advice.
