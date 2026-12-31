---
trigger: model_decision
description: Live energy price lookup, timestamp provenance, entitlement boundaries, and unit-conversion rules for OilPriceAPI.
---

# OilPriceAPI Agent Rules

- When a user asks for live, recent, or historical crude oil, natural gas hub (Waha, Henry Hub, Eastern Gas South, TETCO M3, TTF, JKM), jet fuel, diesel, marine bunker, carbon allowance, or container freight prices, use the bundled `oilpriceapi` MCP tools rather than answering from model memory.
- Preserve units, currency, freshness disclosures, and source observation timestamps verbatim. Never fabricate missing timestamps or substitute `0` for unavailable data.
- When an account-gated tool returns an authentication or entitlement boundary, report the boundary clearly without retrying in a loop or silently substituting a different dataset.
- For volume-to-mass or coal/gas unit conversions, apply the `energy-units` skill and state the density/basis assumption explicitly.
