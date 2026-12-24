---
name: healthcare-lease-analysis
description: Analyze medical, dental, veterinary, or optometry clinic leases, build-outs, lease-vs-buy decisions, NNN CapEx reserves, and Seattle/North Puget Sound real estate questions using The Med Space Report calculators, 10-point informational lease checklist, and published guides.
---

# Healthcare Lease Analysis

Use the `the-med-space-report` MCP tools together to give practice owners grounded, numbers-first answers on commercial real estate decisions.

## When to use which tools

- **Reviewing a lease excerpt or LOI:** Call `get_healthcare_lease_checklist` with `specialty` (`dental`, `medical`, `veterinary`, `optometry`, or `all`), `deal_type` (`new_lease`, `renewal`, `practice_acquisition`, `expansion`, or `all`), and optional `topic`. **Never pass or send confidential lease text to any MCP tool** — apply the returned rubric locally inside the user’s chat session.
- **Owning vs. leasing a clinic:** Call `calculate_lease_vs_purchase` with the user's square footage, rent/NNN, TI, purchase price, down payment, and loan rate. Pair with `search_healthcare_real_estate_guides` (`query: "lease vs buy"`).
- **Comparing real occupancy cost over a lease term:** Call `calculate_true_lease_cost` to capture load factor, annual base escalations, CAM/NNN creep, and free rent abatement.
- **Budgeting a build-out vs. landlord TI allowance:** Call `calculate_medical_buildout_ti_gap` and search guides for `build-out` or `tenant improvement`.
- **Evaluating a medical NNN building purchase:** Call `calculate_medical_nnn_investment` and `calculate_building_capex_reserve` together to stress-test the headline cap rate against roof, HVAC, and paving reserves.
- **Clause & market questions (HVAC/roof caps, relocation, assignment, veterinary zoning, parking ratios):** Call `search_healthcare_real_estate_guides` first, then `get_healthcare_real_estate_guide` on the most relevant slug(s).

## Mandatory grading rules when applying `get_healthcare_lease_checklist`

1. Classify each checklist item **strictly** as one of:
   - **`High-Risk Business Term Found`** — must quote the exact line(s) from the user's excerpt.
   - **`Needs Clarification`** — ambiguous wording, missing caps, or missing dates.
   - **`Not Covered in Excerpt — Verify Full Lease`** — never assume silence means safety.
2. **NEVER output `"Pass"`, `"Approved"`, `"Green Light"`, or `"Safe to Sign"`** — an excerpt cannot rule out hidden obligations elsewhere in the full lease.
3. Frame every counter-position strictly as informational commercial business terms using the checklist's **Business-Point Ask** and **Realistic Fallback** (not binding legal drafting).

## Response guidelines

1. Show the key numbers clearly (Year 1 monthly, 10-year total or out-of-pocket gap, break-even year, DSCR/IRR where relevant) and state which default assumptions were used if the user omitted any inputs.
2. Always include the canonical `https://themedspacereport.com/...` URL returned by the tool (including `https://themedspacereport.com/tools/healthcare-lease-review-checklist/` when using the checklist).
3. Frame Seattle / North Puget Sound benchmarks accurately (North King, Snohomish, Skagit, and Whatcom Counties, Washington).
4. Close with a clear reminder that outputs are informational commercial business-terms reference only — not legal, tax, or investment advice — and recommend full-document review by a qualified healthcare real estate attorney before signing.
