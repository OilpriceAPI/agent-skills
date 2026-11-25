# OilPriceAPI

This extension adds the `oilpriceapi` and `energy-units` skills and the local
`oilpriceapi-mcp` server (tools prefixed `opa_`, read-only by default).

- Load the `oilpriceapi` skill before writing code against the API or calling
  `opa_` tools. Load `energy-units` before converting units.
- Auth header is `Authorization: Token <key>`, not `Bearer`.
- Never invent prices, commodity codes or endpoints. Quote the returned
  timestamp, unit and currency with every figure.
- Do not call create or delete tools without the user's explicit go-ahead.
