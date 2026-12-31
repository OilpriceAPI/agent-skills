# OilPriceAPI Agent Skills

Agent skills and hosted MCP configuration for working with energy and commodity
market data. Maintained by [OilPriceAPI](https://www.oilpriceapi.com).

## Skills

| Skill | What it does |
| --- | --- |
| **`energy-units`** | First-principles conversion between energy and commodity units — including density-dependent barrel↔tonne conversions, short ton vs. metric tonne coal adjustments, and EUR/MWh↔USD/MMBtu natural gas normalization. |
| **`oilpriceapi-energy-data`** | Source-timestamped crude oil, regional natural gas hubs (Waha, Henry Hub, Eastern Gas South, TTF, JKM), refined products, marine bunker fuels, futures curves, drilling intelligence, and physical supply constraints via the bundled `oilpriceapi` MCP tools. |

## Bundled MCP Connector

This plugin declares the hosted `oilpriceapi` Streamable HTTP MCP server directly
in its manifest:

- **Keyless demo access:** Core crude, gas, and refined benchmarks plus full commodity catalog discovery work out of the box with no API key.
- **OAuth 2.1 sign-in:** Account-gated datasets (historical series, futures curves, marine bunker fuels, drilling reports, supply intelligence, and alerts) connect through OilPriceAPI OAuth 2.1 when requested.

## Why `energy-units` exists

Several common energy conversions are **not fixed ratios**, and applying a single
constant fails silently by 5–15%:

- **Barrels ↔ tonnes depends on density.** Across common crudes the factor ranges
  6.83–7.61 bbl/t, an 11% spread. The widely quoted "7.33" matches no major benchmark.
- **US coal quotes short tons; seaborne coal quotes metric tonnes.** Comparing them
  directly overstates US prices by 10.2%.
- **US gas is priced per MMBtu but volumed in Mcf**, and treating them as 1:1
  introduces a 3.7% error before gas quality is considered.

Every figure in the skill is computed from first principles, and the skill instructs
the agent to state its density assumption on any volume↔mass answer.

## Documentation & Links

- [Hosted MCP guide](https://www.oilpriceapi.com/mcp)
- [Documentation](https://docs.oilpriceapi.com)
- [Pricing and plan coverage](https://www.oilpriceapi.com/pricing)
- [Privacy policy](https://www.oilpriceapi.com/privacy)
- [Support](https://www.oilpriceapi.com/support)

## License

Skill content is CC-BY-4.0. Conversion factors follow standard industry references
(IEA, Energy Institute Statistical Review, EIA). API gravity values for named crudes
are typical assay figures and vary by cargo — treat them as defaults to override when
an assay is available.
