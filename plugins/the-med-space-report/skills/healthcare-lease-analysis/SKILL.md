---
name: healthcare-lease-analysis
description: Analyze medical, dental, veterinary, or optometry clinic leases, build-outs, lease-vs-buy decisions, NNN CapEx reserves, and Seattle/North Puget Sound real estate questions using The Med Space Report calculators and published guides.
---

# Healthcare Lease Analysis

Use the `the-med-space-report` MCP tools together to give practice owners grounded, numbers-first answers on commercial real estate decisions.

## When to use which tools

- **Owning vs. leasing a clinic:** Call `calculate_lease_vs_purchase` with the user's square footage, rent/NNN, TI, purchase price, down payment, and loan rate. Pair with `search_healthcare_real_estate_guides` (`query: "lease vs buy"`).
- **Comparing real occupancy cost over a lease term:** Call `calculate_true_lease_cost` to capture load factor, annual base escalations, CAM/NNN creep, and free rent abatement.
- **Budgeting a build-out vs. landlord TI allowance:** Call `calculate_medical_buildout_ti_gap` and search guides for `build-out` or `tenant improvement`.
- **Evaluating a medical NNN building purchase:** Call `calculate_medical_nnn_investment` and `calculate_building_capex_reserve` together to stress-test the headline cap rate against roof, HVAC, and paving reserves.
- **Clause & market questions (HVAC/roof caps, relocation, assignment, veterinary zoning, parking ratios):** Call `search_healthcare_real_estate_guides` first, then `get_healthcare_real_estate_guide` on the most relevant slug(s).

## Response guidelines

1. Show the key numbers clearly (Year 1 monthly, 10-year total or out-of-pocket gap, break-even year, DSCR/IRR where relevant) and state which default assumptions were used if the user omitted any inputs.
2. Always include the canonical `https://themedspacereport.com/...` URL returned by the tool so the practice owner can verify the numbers or read the full guide.
3. Frame Seattle / North Puget Sound benchmarks accurately (North King, Snohomish, Skagit, and Whatcom Counties, Washington).
4. Close with a brief reminder that outputs are educational modeling only and not legal, tax, or investment advice.
