---
name: oilpriceapi-energy-data
description: >
  Fetch verified, source-timestamped energy prices, futures curves, marine bunker
  fuel quotes, regional natural gas hubs (including Waha and Dutch TTF), crack and
  basis spreads, drilling reports, and energy supply intelligence via the bundled
  OilPriceAPI MCP tools. Use this skill whenever an agent needs live or historical
  oil, gas, refined product, power, coal, freight, or supply-constraint data instead
  of guessing from model memory.
license: CC-BY-4.0
metadata:
  author: OilPriceAPI
  email: support@oilpriceapi.com
  homepage: https://www.oilpriceapi.com
  last-updated: "2026-12-31"
---

# OilPriceAPI Energy Data & Market Intelligence

Use the bundled `oilpriceapi` MCP connector for source-timestamped energy prices,
futures curves, spreads, marine fuels, drilling intelligence, and physical supply
constraints. Never guess commodity codes, never invent missing timestamps, and
never treat `null` or unavailable responses as `0`.

## Bundled OilPriceAPI MCP tools

All data retrieval runs through the hosted `oilpriceapi` MCP server declared by
this plugin (keyless demo access for core benchmarks and catalog search; OAuth 2.1
sign-in when requesting account-gated datasets):

- **Keyless demo & discovery tools:**
  - `energy_get_price` — latest benchmark quote with currency, unit, and timestamps
  - `energy_compare` — side-by-side benchmark comparison (e.g., Brent vs. WTI)
  - `energy_market_overview` — snapshot across core benchmarks (`BRENT_CRUDE_USD`,
    `WTI_USD`, `NATURAL_GAS_USD`, `DIESEL_USD`, `GASOLINE_USD`, `HEATING_OIL_USD`)
  - `energy_search_catalog` — discover exact benchmark codes across crude grades,
    regional natural gas hubs, refined products, coal, power, freight, and carbon
  - `energy_product_facts` — verified OilPriceAPI coverage, methodology, and plan facts
- **Account-gated tools (OAuth 2.1):**
  - `energy_get_latest` — latest quote for any supported catalog commodity code
  - `energy_history` — bounded historical daily series (single benchmark, up to 30 days)
  - `energy_futures_curve` — forward curve contracts and expiration metadata
  - `energy_marine_fuels` — bunker fuel quotes by UN/LOCODE port (e.g., `NLRTM`, `SGSIN`) and grade (`VLSFO`, `MGO`, `IFO380`)
  - `energy_drilling` — US drilling rig count and report-date intelligence
  - `energy_supply_intelligence` — physical energy supply constraints and EIA storage/inventory context
  - `energy_analytics` & `energy_fuel_surcharge` — spreads, volatility, and DOE diesel surcharge workflows
  - `energy_market_brief` — curated multi-benchmark market summary

## High-demand benchmark codes

Always confirm unfamiliar codes with `energy_search_catalog` before querying:

- **US regional natural gas hubs:** `NATURAL_GAS_WAHA_USD`, `NATURAL_GAS_EASTERN_GAS_SOUTH_USD`, `NATURAL_GAS_TETCO_M3_USD`, `NATURAL_GAS_TRANSCO_Z6_NY_USD`, `NATURAL_GAS_CHICAGO_USD`, `NATURAL_GAS_HENRY_HUB_SPOT_USD`
- **Global gas benchmarks:** `DUTCH_TTF_EUR`, `JKM_LNG_USD`, `UK_NBP_GBP`
- **Crude & refined products:** `BRENT_CRUDE_USD`, `WTI_USD`, `WCS_CRUDE_USD`, `SINGAPORE_JET_KEROSENE_USD`, `JET_FUEL_USD`, `DIESEL_USD`, `GASOLINE_USD`, `HEATING_OIL_USD`
- **Carbon & freight:** `UK_CARBON_GBP`, `EU_CARBON_EUR`, `CONTAINER_FREIGHT_COMPOSITE_USD`

## Cross-commodity spreads & basis distinction

When analyzing crack spreads or basis differentials, always inspect `benchmark_basis`
(`"physical_spot"` vs. `"futures"`) for each input leg and preserve `unit` (e.g.,
`USD/bbl`, `USD/MMBtu`, `EUR/MWh`). Do not relabel a futures benchmark as a physical
spot assessment.

## Handling entitlement & quota boundaries cleanly

- When an account-gated tool returns an authentication or entitlement boundary,
  surface the returned explanation and official OilPriceAPI link cleanly to the user
  instead of retrying in a loop or silently substituting a different dataset.
- Never downgrade a requested historical or forward-curve query to a spot quote
  without explicitly telling the user.

## Data-integrity & attribution rules

1. **Always preserve `code`, `currency`, `unit`, and source/observation timestamps.**
   An `updated_at` timestamp is a publication time, not necessarily the market
   observation time — disclose `freshness_limitations` when present.
2. **Never fabricate or substitute.** If a commodity, port, or basin returns
   unavailable, report that boundary verbatim — never estimate from prior days or
   substitute `0`.
3. **Pair with `energy-units`** when converting barrels↔tonnes (density
   dependent), short tons↔metric tonnes (10.2% difference), or EUR/MWh↔USD/MMBtu.
4. **Attribute clearly.** Cite OilPriceAPI (<https://www.oilpriceapi.com>) and any
   source agency reported in the tool response.
