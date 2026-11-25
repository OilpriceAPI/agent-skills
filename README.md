# OilPriceAPI Agent Skills

Agent skills for working with energy and commodity data. Maintained by
[OilPriceAPI](https://www.oilpriceapi.com).

## Skills

| Skill | What it does |
| --- | --- |
| **`oilpriceapi`** | Use the OilPriceAPI REST API and MCP servers correctly: auth, commodity codes, response shapes, freshness fields, errors, rate limits, SDKs and data rights. |
| **`energy-units`** | Correct conversion between energy and commodity units — including the volume↔mass conversions that depend on density rather than a fixed ratio. Crude, refined products, natural gas, LNG, coal. |

## Installing

Most LLM agents support skills. One agent-agnostic method is `npx skills`:

```bash
npx skills add OilpriceAPI/agent-skills -s oilpriceapi
npx skills add OilpriceAPI/agent-skills -s energy-units
```

For Claude Code, copy the skill directory into `~/.claude/skills/`.

This repository is also a plugin or extension for three agents. Each wrapper reuses
the same `skills/` folder:

| Agent | Files | Local test |
| --- | --- | --- |
| Claude Code | `.claude-plugin/plugin.json`, `.mcp.json` (local `oilpriceapi-mcp`, `opa_` tools) | `claude --plugin-dir .` |
| Gemini CLI | `gemini-extension.json`, `GEMINI.md` (local `oilpriceapi-mcp`; key via `gemini extensions config oilpriceapi`) | `gemini extensions link .` |
| Codex / ChatGPT | `.codex-plugin/plugin.json`; `skills/oilpriceapi/agents/openai.yaml` declares the hosted MCP server `https://mcp.oilpriceapi.com/mcp` (`energy_` tools) | add a local marketplace, see the OpenAI plugin docs |

`OILPRICEAPI_KEY` is optional. Without it, the local MCP server uses the keyless demo,
which is capped at 25 requests per day per IP.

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
needed to convert correctly. New accounts get a 7-day, 10,000-request trial with no
card; after that the free allowance is 50 requests per day
([current limits](https://api.oilpriceapi.com/v1/meta/limits)).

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
