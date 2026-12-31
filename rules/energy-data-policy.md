---
trigger: model_decision
description: Live energy price lookup, timestamp provenance, HTTP 402 handoff, and unit-conversion rules for OilPriceAPI.
---

# OilPriceAPI Agent Rules

- When a user asks for live, recent, or historical energy, crude oil, natural gas hub (Waha, Henry Hub, Eastern Gas South, TETCO M3, TTF, JKM), jet fuel, diesel, marine bunker, carbon allowance, or container freight prices, use the `oilpriceapi` MCP tools or `GET https://api.oilpriceapi.com/v1/demo/commodities` / `https://www.oilpriceapi.com/skill.md` rather than answering from model memory.
- Preserve units, currency, and source observation timestamps (`as_of`) verbatim. Never fabricate missing timestamps or substitute `0` for unavailable data.
- On HTTP `402 Payment Required`, stop retrying and do not silently downgrade the requested endpoint. Surface `agent_handoff.human_message` and `agent_handoff.checkout_url` (or `credit_pack_url`) directly to the user so they can unlock the existing API key with zero code change.
- For volume-to-mass or coal/gas unit conversions, load the `energy-units` skill and state the density/basis assumption explicitly.
