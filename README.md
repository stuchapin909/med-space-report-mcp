# The Med Space Report — Remote MCP Server & Agent Plugin

[![MCP Endpoint](https://img.shields.io/badge/MCP-Streamable%20HTTP-0f766e)](https://themedspacereport.com/mcp/)
[![Auth](https://img.shields.io/badge/Auth-None%20(Read--Only)-2563eb)](https://themedspacereport.com/mcp/)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate.svg)](LICENSE)

Free, read-only healthcare commercial real estate calculators and plain-English medical, dental, veterinary, and optometry lease guides covering **Seattle and North Puget Sound** (North King, Snohomish, Skagit, and Whatcom Counties), Washington State.

Published by **[The Med Space Report](https://themedspacereport.com/)** · Edited by **[Stuart Chapin](https://www.stuartchapin.net/)**

---

## Live Endpoint

| Field | Value |
| :--- | :--- |
| **Endpoint URL** | `https://themedspacereport.com/mcp/` *(include trailing slash)* |
| **Transport** | Streamable HTTP (stateless, JSON-RPC 2.0) |
| **Authentication** | None (public, read-only) |
| **Server Card** | `https://themedspacereport.com/.well-known/mcp/server-card.json` |
| **AI Docs (`llms.txt`)** | `https://themedspacereport.com/llms.txt` |
| **Privacy Policy** | `https://themedspacereport.com/privacy/` |

---

## Tools (7 Read-Only Tools)

Every tool explicitly sets `readOnlyHint: true`, `destructiveHint: false`, `idempotentHint: true`, and `openWorldHint: false`.

| Tool | Purpose |
| :--- | :--- |
| `calculate_lease_vs_purchase` | Compare 10-year clinic lease vs. purchase cost, TI cash, loan paydown, appreciation, and break-even year. |
| `calculate_true_lease_cost` | Model load factor, annual base rent bumps, CAM/NNN creep, free rent credits, and out-of-pocket TI gap. |
| `calculate_medical_buildout_ti_gap` | Estimate hard construction, soft costs, contingency, equipment/IT, and financed monthly gap payment. |
| `calculate_medical_nnn_investment` | Stress-test headline medical NNN cap rates against non-reimbursed roof, HVAC, and paving reserves, DSCR, and IRR. |
| `calculate_building_capex_reserve` | Convert remaining useful life on roof, rooftop HVAC, and paving into an annual $/SF reserve and 5/10-year forecast. |
| `search_healthcare_real_estate_guides` | Search live published Seattle & North Puget Sound healthcare real estate guides. |
| `get_healthcare_real_estate_guide` | Retrieve full published text, metadata, and canonical URL for a guide by slug. |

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

- *"Compare leasing vs. buying a 3,500 SF dental clinic at $34/SF NNN ($12 CAM) vs. purchasing for $1.85M with 15% down at 6.5%."*
- *"What is the true 10-year cost of a 2,800 USF medical lease with a 15% load factor, $36/RSF base rent, 3% bumps, and $12/RSF CAM?"*
- *"Estimate my out-of-pocket TI gap for a 3,000 SF dental build-out at $275/SF hard cost with $65/SF landlord TI."*
- *"Search The Med Space Report for guides on HVAC and roof traps in medical NNN leases."*
- *"Estimate the annual roof, HVAC, and paving CapEx reserve for a 10,000 SF medical building."*

---

## Disclaimer

This repository contains public MCP discovery metadata, registry manifests, and an Agent Plugins 1.0 wrapper pointing to the live endpoint hosted on [The Med Space Report](https://themedspacereport.com/). All calculator outputs and guide content are educational modeling only and do not constitute legal, tax, or investment advice.
