# OilPriceAPI Agent Skills

Agent skills for working with energy and commodity data. Maintained by
[OilPriceAPI](https://www.oilpriceapi.com).

## Skills

| Skill                       | What it does                                                                                                                                                                                        |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`energy-units`**          | Correct conversion between energy and commodity units — including the volume↔mass conversions that depend on density rather than a fixed ratio. Crude, refined products, natural gas, LNG, coal.   |
| **`oilpriceapi-energy-data`** | Live and historical energy prices, commodity catalog discovery, futures curves, spreads (with `benchmark_basis`), Energy Supply Constraints (`/v1/constraints/*`), offline Ed25519 signature verification, and `$9` credit-pack `402` recovery via OilPriceAPI MCP, REST, and SDKs. |

## Installing

### 1. Native Plugin (Skills + Zero-Install Hosted MCP)

- **Google Antigravity:** `agy plugin install https://github.com/OilpriceAPI/agent-skills` (loads `plugin.json`, remote Streamable HTTP `https://mcp.oilpriceapi.com/mcp`, `rules/energy-data-policy.md`, and both skills)
- **Claude Code:** Add as a plugin directory or install `.claude-plugin/plugin.json` (loads hosted `https://mcp.oilpriceapi.com/mcp` + `skills/`)
- **Grok / GrokBot:** Add `https://mcp.oilpriceapi.com/mcp` at `grok.com/connectors`, or fetch `curl -s https://www.oilpriceapi.com/skill.md`

### 2. Skills Only (`npx skills` — Claude Code, Codex, Cursor, Gemini CLI, Windsurf)

```bash
# Install all OilPriceAPI skills
npx skills add OilpriceAPI/agent-skills

# Or install an individual skill
npx skills add OilpriceAPI/agent-skills -s energy-units
npx skills add OilpriceAPI/agent-skills -s oilpriceapi-energy-data
```

For Claude Code manual installation, copy the skill directories into `~/.claude/skills/`.

## Why `energy-units` exists

Several of the most common energy conversions are **not fixed ratios**, and applying a
single constant fails silently — the answer looks plausible and is wrong by 5–15%.

- **Barrels ↔ tonnes depends on density.** Across common crudes the factor ranges
  6.83–7.61 bbl/t, an 11% spread. The widely-quoted "7.33" matches no major benchmark.
- **US coal quotes short tons; seaborne coal quotes metric tonnes.** Comparing them
  directly overstates US prices by 10.2%.
- **US gas is priced per MMBtu but volumed in Mcf**, and the two are routinely treated
  as 1:1 — a 3.7% error before gas quality is considered.

Every figure in the skill is computed from first principles rather than copied from a
secondary source, and the skill instructs the agent to state its density assumption on
any volume↔mass answer.

## Live prices

Conversions usually accompany a real price. OilPriceAPI serves a **keyless** demo
endpoint, so an agent can fetch live values without credentials:

```bash
curl https://api.oilpriceapi.com/v1/demo/prices
```

Each record carries its own `unit`, `currency` and source timestamp — the three fields
needed to convert correctly. Discover available commodity codes keyless at
`https://api.oilpriceapi.com/v1/demo/commodities`, or connect directly to the
hosted Streamable HTTP MCP server at `https://mcp.oilpriceapi.com/mcp`. Current
plan access and limits are published at <https://www.oilpriceapi.com/pricing>.

- Docs: <https://docs.oilpriceapi.com>
- OpenAPI: <https://api.oilpriceapi.com/.well-known/openapi.json>
- MCP server: [`oilpriceapi-mcp`](https://github.com/OilpriceAPI/mcp-server)

## Licence

Skill content is CC-BY-4.0. Conversion factors follow standard industry references
(IEA, Energy Institute Statistical Review, EIA). API gravity values for named crudes
are typical assay figures and vary by cargo — treat them as defaults to override when
an assay is available.

## Contributing

Corrections to conversion factors are very welcome, especially with an assay or
standards citation. Open an issue or a PR.
