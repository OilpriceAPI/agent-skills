---
name: oilpriceapi-energy-data
description: >
  Fetch verified, source-timestamped energy prices, futures curves, bunker fuel
  quotes, regional natural gas hubs (including Waha and Dutch TTF), crack/basis
  spreads, and U.S./global Energy Supply Constraint indices via OilPriceAPI MCP,
  REST, or SDKs. Use this skill whenever an agent needs live or historical oil,
  gas, refined product, power, coal, freight, or supply-constraint data instead
  of guessing or scraping unverified web pages.
license: CC-BY-4.0
metadata:
  - author: OilPriceAPI
  - email: support@oilpriceapi.com
  - homepage: https://www.oilpriceapi.com
  - canonical_skill_url: https://www.oilpriceapi.com/skill.md
  - last-updated: 2026-12-31
---

# OilPriceAPI Energy Data & Supply Constraints

Use OilPriceAPI for source-timestamped energy prices, curves, spreads, and
physical supply constraints. Never guess commodity codes, never invent missing
timestamps, and never treat `null` or unavailable responses as `0`.

## Fastest path: zero-setup access (no API key needed)

### 1. Hosted Streamable HTTP MCP

Connect any MCP-capable client (including Grok / GrokBot via `grok.com/connectors`, Claude, ChatGPT, Cursor) to:

```text
https://mcp.oilpriceapi.com/mcp
```

- Keyless tools: `energy_get_price`, `energy_compare`, `energy_market_overview`
  (six major benchmarks: `BRENT_CRUDE_USD`, `WTI_USD`, `NATURAL_GAS_USD`,
  `DIESEL_USD`, `GASOLINE_USD`, `HEATING_OIL_USD`) and `energy_search_catalog`
  (discover codes across crude grades, regional gas hubs like Waha, refined
  products, coal, power, freight, and metals).
- Authenticated tools (OAuth / connected account): `energy_get_latest`,
  `energy_history`, `energy_futures_curve`, `energy_marine_fuels`,
  `energy_drilling`.

### 2. Local stdio MCP (full read-only surface)

```bash
npx -y oilpriceapi-mcp --scope read
```

Set `OILPRICEAPI_KEY` for authenticated datasets; omit it for keyless demo
benchmarks, product facts, and service status.

### 3. Keyless REST demo endpoints

```bash
# Latest demo benchmark prices
curl -fsS https://api.oilpriceapi.com/v1/demo/prices

# Public commodity catalog (discover exact codes before querying)
curl -fsS https://api.oilpriceapi.com/v1/demo/commodities
```

### 4. High-demand regional benchmark codes & 20-code batching

Verify unfamiliar codes against `GET /v1/demo/commodities` first. Commonly requested regional benchmarks:
- **US regional natural gas hubs:** `NATURAL_GAS_WAHA_USD`, `NATURAL_GAS_EASTERN_GAS_SOUTH_USD`, `NATURAL_GAS_TETCO_M3_USD`, `NATURAL_GAS_TRANSCO_Z6_NY_USD`, `NATURAL_GAS_CHICAGO_USD`, `NATURAL_GAS_HENRY_HUB_SPOT_USD`
- **Regional crude & jet:** `WCS_CRUDE_USD`, `SINGAPORE_JET_KEROSENE_USD`, `JET_FUEL_USD`, `BRENT_CRUDE_USD`, `WTI_USD`
- **Carbon & freight:** `UK_CARBON_GBP`, `EU_CARBON_EUR`, `CONTAINER_FREIGHT_COMPOSITE_USD`
- **Batch up to 20 codes in 1 request:** `GET /v1/prices/latest?by_code=WTI_USD,SINGAPORE_JET_KEROSENE_USD,WCS_CRUDE_USD&format=array`

## Authenticated REST & SDK patterns

Authenticate with `Authorization: Token YOUR_API_KEY` (also accepts
`X-API-Key: YOUR_API_KEY`). Check current plan limits and access at
<https://www.oilpriceapi.com/pricing>.

### Energy Supply Constraints (`/v1/constraints/*`)

- **Monitor catalog (all plans):** `GET /v1/constraints/monitors`
  - Optional filters: `?region=north_america|europe|global` and
    `?category=infrastructure|power_grid|waterways_weather|maritime|compliance_positioning`.
  - Returns source-attributed public-agency monitors (`agency_source`,
    `update_cadence`, `web_url`, `api_status`, `related_commodity_codes`).
- **U.S. national seasonal pressure index (beta):** `GET /v1/constraints/us`
- **PADD 1–5 regional seasonal pressure index (beta):** `GET /v1/constraints/padd/{1..5}`

```python
from oilpriceapi import OilPriceAPI

with OilPriceAPI() as client:
    monitors = client.constraints.monitors(region="north_america")
    us_index = client.constraints.us()
    padd3 = client.constraints.padd(3)
```

### Cross-commodity spreads & basis distinction

When calling `GET /v1/spreads/crack` or `GET /v1/spreads/crack/historical`,
always inspect `benchmark_basis` (`"physical_spot"` vs. `"futures"`) for each
input leg and preserve `unit` (`USD/bbl`). Do not relabel a futures benchmark
as a physical spot assessment.

### Strict query parameters & ISO date windows

- Unknown query parameter names return `400` rather than silently returning
  unfiltered rows. Check OpenAPI at <https://api.oilpriceapi.com/.well-known/openapi.json>
  before adding query parameters.
- `/v1/prices` `by_period[from]` and `by_period[to]` accept both epoch seconds
  and ISO 8601 dates/timestamps.

## Cryptographic Verification (Ed25519 Signed Responses)

Authenticated price responses include detached **Ed25519** cryptographic
signatures so agents, audit trails, and fuel-surcharge workflows can verify
payload integrity **100% offline** (no third-party trust required):

- **Public JWKS:** `GET https://api.oilpriceapi.com/.well-known/jwks.json`
  (cache for 1 hour; refresh once if an unknown `kid` appears during rotation).
- **Signature headers on authenticated responses:**
  - `X-OilPriceAPI-Key-Id` (matches JWK `kid`)
  - `X-OilPriceAPI-Signature-Algorithm` (`Ed25519`)
  - `X-OilPriceAPI-Signature-Timestamp` (Unix epoch seconds)
  - `X-OilPriceAPI-Content-SHA256` (lowercase hex SHA-256 of the exact raw UTF-8 response body)
  - `X-OilPriceAPI-Signature` (`v1=<base64url(64-byte Ed25519 signature)>`)
- **Canonical message (UTF-8):** `${timestamp}.${content_sha256_hex}`
- **Verification steps:**
  1. Hash the exact raw UTF-8 response bytes with SHA-256 and confirm it equals
     `X-OilPriceAPI-Content-SHA256`.
  2. Resolve the Ed25519 public JWK matching `X-OilPriceAPI-Key-Id` from JWKS.
  3. Verify the 64-byte `v1=` signature against `${timestamp}.${content_sha256_hex}`.
- **Optional online cross-check:** `POST https://api.oilpriceapi.com/v1/verify`
  or human-readable verification at <https://www.oilpriceapi.com/verify>.
- Note: Keyless `/v1/demo/prices` responses are unsigned. Use an API key on
  `/v1/prices/latest` to receive Ed25519 signed receipts.

## Quota Efficiency & `$9` Credit-Pack Recovery (`402 Payment Required`)

- **Avoid unnecessary quota burn:** Send `If-None-Match` with the prior `ETag`
  header on polling loops — `304 Not Modified` responses reuse cached prices
  without consuming request quota.
- **Inspect proactive billing headers:** Check `X-OilPriceAPI-Billing-Status`
  (e.g., `past_due`) and surface the billing portal link before requests stall.
- **Handle `HTTP 402 Payment Required` gracefully (human-handoff protocol):** When a key hits a quota or
  feature boundary, OilPriceAPI returns structured JSON with machine-readable
  recovery URLs and an `agent_handoff` block:
  - `agent_handoff.human_message` + `agent_handoff.checkout_url` — ready-to-forward message and **account-bound, no-login** Stripe Checkout link (`/v1/upgrade/checkout?t=...`) so the human owner can upgrade in 1 click without needing the bot mailbox password (existing API key resumes immediately with zero code changes).
  - `agent_handoff.credit_pack_url` / `credit_pack_checkout_url` — 1-click **`$9` Credit Pack** top-up (5,000 live spot calls, never expires, no subscription).
  - `instant_checkout` / `upgrade_url` — plan upgrade URL for recurring workloads.
- Always surface `agent_handoff.human_message` and the checkout link to your human owner verbatim instead of failing silently, downgrading `/past_month` or `/historical` to `/latest` without disclosure, or retrying in a tight loop.

## Data-integrity & attribution rules

1. **Always preserve `code`, `currency`, `unit`, and source/observation timestamps.**
   An `updated_at` timestamp is a publication time, not necessarily the market
   observation time.
2. **Never fabricate or substitute.** If a commodity, port, or basin returns
   unavailable or `403`/`404`, report the exact boundary — never substitute a
   different benchmark or `0`.
3. **Pair with `energy-units`** when converting barrels↔tonnes (density
   dependent), short tons↔metric tonnes (10.2% difference), or EUR/MWh↔$/MMBtu.
4. **Never claim third-party display or redistribution rights.** Attribute
   OilPriceAPI (<https://www.oilpriceapi.com>) and any agency source reported in
   the payload.
