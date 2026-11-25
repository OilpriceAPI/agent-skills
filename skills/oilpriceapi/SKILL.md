---
name: oilpriceapi
description: >
  Fetch source-timestamped oil, gas, refined-product, futures, marine-fuel and
  related energy data from OilPriceAPI over REST or MCP, and integrate the API
  in code correctly. Use when a user or agent needs latest or historical energy
  prices, commodity codes, carrier fuel surcharges, market briefs, price watches,
  or an OilPriceAPI client, SDK or MCP setup. Do not use for legal, trading or
  investment advice, and never invent prices, commodity codes or endpoints.
license: CC-BY-4.0
metadata:
  author: OilPriceAPI
  homepage: https://www.oilpriceapi.com
  docs: https://docs.oilpriceapi.com
  openapi: https://api.oilpriceapi.com/swagger.yaml
  mcp: https://www.oilpriceapi.com/mcp
  last-verified: "2026-11-25"
---

# OilPriceAPI

Use OilPriceAPI correctly from code, a shell or an MCP client. Prefer the live
contract below over memory. Do not invent endpoints, commodity codes, prices or
entitlements.

## Discover the contract first

| Resource | Purpose |
| --- | --- |
| [Product facts](https://api.oilpriceapi.com/product-facts.json) | Reviewed offer, auth header, first request, demo URL, data-rights wording |
| [Backend OpenAPI](https://api.oilpriceapi.com/swagger.yaml) | Authoritative operations, parameters and schemas |
| [Docs OpenAPI](https://docs.oilpriceapi.com/openapi.yaml) | May describe operations not yet in the backend spec; confirm the endpoint page before generating a client |
| [Docs index](https://docs.oilpriceapi.com/llms.txt) | Task-specific reference pages |
| [Agent quickstart](https://docs.oilpriceapi.com/agent-quickstart.md) | Credentials, response shapes, retries, freshness, write authorization |
| [Commodity catalog](https://docs.oilpriceapi.com/api-reference/commodities/list) and `GET /v1/commodities` | Supported codes, currencies and units |
| [Tier limits](https://api.oilpriceapi.com/v1/meta/limits) | Machine-readable plan quotas, no key required. Do not hardcode limits |
| [Status page](https://status.oilpriceapi.com) and `GET /v1/status` | Human status page and machine health check |

Do not derive endpoint names from marketing URLs. An operation in a schema is
not proof the current account can call it.

## Authentication

- Origin `https://api.oilpriceapi.com`; versioned base `https://api.oilpriceapi.com/v1`.
- Send `Authorization: Token YOUR_API_KEY`. The scheme is `Token`, not `Bearer`.
- Read the key from the `OILPRICEAPI_KEY` environment variable. Keep it out of
  chat, browser code, source control and logs.
- New accounts get a 7-day, 10,000-request trial with no credit card. After the
  trial, the free allowance is 50 requests per day. Dataset access and limits
  vary by plan, source and entitlement. Re-read `product-facts.json` and
  `/v1/meta/limits` rather than quoting these numbers.
- Keyless demo: `GET /v1/demo/prices` (and `/v1/demo/prices/{code}`). It returns
  `data.prices[]` with `updated_at`, and allows 25 requests per UTC day per IP.
  Past that it returns 429 `DEMO_RATE_LIMIT_EXCEEDED` with `retry_after`. The
  demo is a separate contract, not a fixture for authenticated endpoints.

First authenticated request:

```bash
curl --fail-with-body --max-time 10 \
  "https://api.oilpriceapi.com/v1/prices/latest?by_code=BRENT_CRUDE_USD" \
  -H "Authorization: Token ${OILPRICEAPI_KEY:?Set OILPRICEAPI_KEY first}"
```

## Core REST workflows

All paths below are under `/v1` and appear in the backend OpenAPI.

**Prices and catalog (start here)**

- `GET /prices/latest`: latest value for one code or a comma-separated list.
  - Omitting `by_code` returns `BRENT_CRUDE_USD`, not the full catalog.
  - Accepted query parameters are `by_code`, `by_type` (`spot_price` or
    `daily_average_price`), `by_source`, `partial` and a few legacy selectors.
    Anything else returns 400 `UNKNOWN_PARAMETERS` listing the allowed names.
    There is no date or currency-conversion parameter on this endpoint.
  - `by_source` asks for one source. Check the returned `source` field on
    every row rather than assuming the filter was applied.
  - Multi-code requests are capped at 20 codes. By default one invalid code
    fails the request. With `partial=true` (API key required) valid codes are
    returned in `data.prices` and rejected ones in `data.missing` with a reason.
- `POST /prices/batch`: batch latest lookup. Read the operation in the OpenAPI
  before calling.
- `GET /prices/past_day`, `/prices/past_week`, `/prices/past_month`,
  `/prices/past_year`: fixed-window history.
- `GET /prices/historical`: custom range. `by_code` is required, at most 5 codes
  (a sixth returns 422 `TOO_MANY_COMMODITIES`). Uses `start_date`, `end_date`,
  `interval`, `per_page` (max 500) and `Link` pagination headers. A free account
  gets 402 because history needs a paid plan or an active trial.
- `GET /commodities`, `GET /commodities/{code}`, `GET /commodities/{code}/coverage`,
  `GET /commodities/categories`: the catalog. Look codes up here.
- `GET /prices/all`: every series the account can read, in one call. Access
  varies by plan and entitlement.

**Agent helpers**

- `GET /market-brief`: multi-commodity snapshot with forecasts.
- `GET /subscriptions`, `POST /subscriptions`, `DELETE /subscriptions/{id}`,
  pause and resume: persistent price watches.
- `GET /subscriptions/events`: poll watch events with the returned `cursor`
  passed back as `since`. Polling it does not consume the monthly request quota.

**Carrier fuel surcharges** (use these when the task is a carrier surcharge, not
a crude benchmark)

- `GET /fuel-surcharge`, `/fuel-surcharge/{carrier}/latest`, `/fuel-surcharge/{carrier}/history`
- `GET /fuel-surcharge/parcel`, `/fuel-surcharge/parcel/{carrier}/latest`, `/fuel-surcharge/parcel/{carrier}/history`
- `GET /fuel-surcharge/calculate`

**Other families**

The backend OpenAPI also covers marine fuels, futures, diesel and gasoline
prices, storage, drilling, wells and rigs, spreads, alerts, webhooks, and
account and key management. Access depends on plan, source and account grants;
aviation fuel is a licensed pilot dataset. Read the endpoint page and the actual
error before building on a gated dataset.

Website tools such as the fuel surcharge calculator or `/energy-constraints`
pages are not a substitute for the REST contract.

## Interpret prices before using them

- Check the HTTP status and the JSON envelope before reading a price. HTTP 200
  alone does not prove the requested series is present or usable.
- A single `by_code` returns a flat object at `data`. Several codes return an
  array at `data.prices`. Match rows on the returned `code` and handle missing
  codes explicitly.
- Aliases resolve to a canonical series (for example `ASPHALT_USD` is served as
  `BITUMEN_USD`). The returned `code` is the real series; `requested_code` and
  `alias_of` disclose the mapping.
- `as_of` is the source observation time; `collected_at` is ingestion time.
  Never use `created_at` or the request time in place of a missing `as_of`.
  Missing source time means unknown, not current.
- Keep stale and synthetic signals: `stale: true`, `data_status: "stale"`,
  `freshness` status, or `synthetic: true` (a carried-forward value). Any one of
  them keeps the stale warning. A missing flag means unknown, not fresh.
- Series have different cadences. Some are monthly or quarterly statistics, not
  live assessments (Mars and LLS are monthly EIA first-purchase prices). Compare
  `as_of` per series in a multi-code response.
- Keep code, currency, unit, timestamp, source and freshness fields with every
  value you pass on.
- Do not treat spot prices, front-month futures, retail fuel and assessments as
  interchangeable. Check the catalog before comparing or calculating.

## Errors and rate limits

| Response | Next action |
| --- | --- |
| 400 `invalid_code` or `UNKNOWN_PARAMETERS` | Fix the request from the catalog or the `allowed_parameters` list. Do not retry unchanged input |
| 401 | Check the key and the `Token` scheme. Ask the account owner to repair credentials; never print them |
| 402 / 403 | Read the error. Explain the plan or entitlement needed. Never purchase or upgrade automatically |
| 404 | Check the path and identifier against the endpoint reference |
| 422 | Read the error fields (for example `max_codes`) and reduce the request |
| 429 | Honor `Retry-After` when present. A spent quota may need its reset, not short retries |
| Timeout or transient 5xx | For reads, bounded exponential backoff with jitter, at most two retries within the caller's deadline |
| 200 with missing or stale data | Report the limitation. Do not invent a value |

Every plan also has a burst limit of 60 requests per 60 seconds per key. Quota
headers include `X-RateLimit-Limit` and `X-RateLimit-Remaining`; read
`/v1/meta/limits` for the current plan quotas.

## MCP: two different servers

Prefer MCP when the client already speaks it. Do not mix the two tool sets.

1. **Local npm package `oilpriceapi-mcp`** (stdio; registry name
   `io.github.OilpriceAPI/mcp-server`). Tools are prefixed `opa_`.
   - Scope is `read` by default. The four write tools
     (`opa_create_price_alert`, `opa_delete_price_alert`,
     `opa_create_price_subscription`, `opa_delete_subscription`) are hidden
     unless started with `--scope write` or `OILPRICEAPI_MCP_SCOPE=write`.
     `opa_test_price_alert` is a dry run and changes nothing.
   - Without `OILPRICEAPI_KEY` it runs in keyless demo mode for a limited set
     of benchmarks.
   - Generate client config with `npx -y oilpriceapi-mcp --config <client>`,
     where client is `claude-code`, `claude-desktop`, `cursor`, `vscode`,
     `cline` or `windsurf`. List tools with `npx -y oilpriceapi-mcp --list-tools`.
2. **Hosted server `https://mcp.oilpriceapi.com/mcp`** (Streamable HTTP;
   registry name `io.github.OilpriceAPI/hosted-energy`). Nine read-only
   `energy_*` tools.
   - Without an account: `energy_get_price`, `energy_compare` and
     `energy_market_overview`, limited to a small benchmark set.
   - With a linked OilPriceAPI account (anonymous calls get a 401 sign-in
     challenge): `energy_get_latest`, `energy_search_catalog`,
     `energy_history`, `energy_futures_curve`, `energy_marine_fuels`,
     `energy_drilling`. Access follows the account's plan.
   - Run `tools/list` against the server for the current set. Alerts and
     watches live only in the npm package.

Discovery: <https://www.oilpriceapi.com/.well-known/mcp.json> and
<https://www.oilpriceapi.com/mcp>.

Start with read-only price discovery. Tools that create or delete watches,
alerts, webhooks or keys change account state: get explicit authorization for
that specific change first. A key's technical permission is not the user's
intent. After a timed-out write, list existing resources before retrying.

## Official SDKs

| Language | Package | Install |
| --- | --- | --- |
| Python | `oilpriceapi` | `pip install oilpriceapi` |
| Node.js | `oilpriceapi` | `npm install oilpriceapi` |
| Go | `github.com/OilpriceAPI/oilpriceapi-go` | `go get github.com/OilpriceAPI/oilpriceapi-go` |
| PHP | `oilpriceapi/oilpriceapi` | `composer require oilpriceapi/oilpriceapi` |

There is no official Ruby gem or C#/NuGet package. Use plain HTTP with the
`Token` header in those languages.

## Data rights and claims

OilPriceAPI sells API access, normalization, monitoring and delivery. Standard
plans do not grant ownership of underlying source data or unrestricted raw-data
redistribution rights. Read <https://www.oilpriceapi.com/legal/data-usage>
before public display or redistribution.

Do not give trading, investment or legal advice from these prices. Quote the
returned timestamp, unit and currency with every figure.

## x402 is not a live payment API

`GET /v1/x402/prices/latest` is a live route, but it is not in the published
OpenAPI and is not a working price feed or micropayment flow. It returns HTTP
402 with `error.code` `X402_PAYMENT_NOT_ENABLED`, a message that x402 payments
are not enabled and the route is measuring discovery demand, an empty
`data.prices`, and the header `x-oilpriceapi-x402-discovery: measurement-only`.
Do not build a payment flow on it, do not retry it as a price endpoint, and do
not tell users they can pay per request this way.

## Pitfalls checklist

- `Bearer` instead of `Token`.
- Reading a single-code `data` object as a `data.prices` array, or the reverse.
- Using `created_at` or the request time as the observation time.
- Inventing commodity codes or comparing unlike series.
- Expecting `/prices/latest` with no `by_code` to return every commodity.
- Adding date or currency parameters to `/prices/latest` (400 `UNKNOWN_PARAMETERS`).
- Requesting more than 5 codes from `/prices/historical`.
- Calling write MCP tools without explicit authorization and write scope.
- Mixing hosted `energy_*` tools with local `opa_*` tools.
- Hardcoding plan limits instead of reading `/v1/meta/limits`.
- Silently substituting a missing or stale value.
