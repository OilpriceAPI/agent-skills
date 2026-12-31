---
name: energy-units
description: >
  Convert between energy and commodity units correctly, including the conversions that
  depend on physical properties rather than fixed ratios. Use this skill whenever a user
  converts crude oil between barrels and tonnes, converts natural gas between MMBtu, MWh,
  therms, GJ, Mcf or m3, converts coal between short tons and metric tonnes, works with
  API gravity or specific gravity, normalises prices quoted in different units or
  currencies, or asks how much energy is in a quantity of fuel. Also use when a user is
  comparing prices across benchmarks quoted in different units (Brent in $/bbl vs Dutch
  TTF in EUR/MWh vs Newcastle coal in $/tonne), or when a conversion result looks
  suspiciously wrong. Covers crude oil, refined products, natural gas, LNG, coal and
  carbon.
license: CC-BY-4.0
metadata:
  author: OilPriceAPI
  email: support@oilpriceapi.com
  homepage: https://www.oilpriceapi.com
  last-updated: "2026-08-05"
---

# Energy and commodity unit conversion

Energy units break the usual rules of unit conversion: several of the most common
conversions are **not fixed ratios**. They depend on the physical properties of the
specific substance. Applying a single constant is the most frequent error in this
domain, and it is silent — the answer looks plausible and is wrong by 5–15%.

## The single most important rule

**Volume ↔ mass for liquids is density-dependent. There is no universal barrels-per-tonne
constant.**

Anyone who tells you "7.33 barrels per tonne" is quoting the figure for a light crude of
roughly 33° API. Use it for Maya or Basrah Heavy and you will be materially wrong.

```
tonnes = barrels x density_kg_per_m3 x 0.1589873 / 1000
barrels = tonnes x 1000 / (density_kg_per_m3 x 0.1589873)
```

`0.1589873` is m³ per barrel (exact by definition: 42 US gallons).

### API gravity → density

API gravity is how the industry states crude density. Convert before doing anything else:

```
specific_gravity = 141.5 / (API + 131.5)
density_kg_per_m3 = specific_gravity x 999.016     # water at 60F
```

| Crude        | API  | Specific gravity | kg/m³ | bbl per tonne |
| ------------ | ---- | ---------------- | ----- | ------------- |
| WTI          | 39.6 | 0.8270           | 826.2 | **7.61**      |
| Brent        | 38.3 | 0.8333           | 832.5 | **7.56**      |
| Urals        | 31.7 | 0.8670           | 866.2 | **7.26**      |
| Dubai        | 31.0 | 0.8708           | 869.9 | **7.23**      |
| Basrah Heavy | 24.7 | 0.9059           | 905.0 | **6.95**      |
| Maya         | 22.0 | 0.9218           | 920.9 | **6.83**      |

**Range across common crudes is 6.83–7.61 bbl/t — an 11% spread.** State the assumed API
gravity in your answer, always. If the user has not specified a crude, ask rather than
guessing.

Every figure above is computed from the two formulas, not copied from a secondary
source. Recompute rather than interpolate — and note that the widely-quoted "7.33
bbl/t" corresponds to no major benchmark.

### Refined products (fixed enough to tabulate)

| Product         | bbl per tonne |
| --------------- | ------------- |
| LPG             | 11.6          |
| Gasoline        | 8.53          |
| Jet / kerosene  | 7.88          |
| Gasoil / diesel | 7.46          |
| Fuel oil (HSFO) | 6.66          |
| VLSFO           | 6.35          |

## Natural gas — fixed ratios, universally fumbled

Energy equivalents are exact. The volume relationships are not.

```
1 MMBtu  = 0.293071 MWh = 1.055056 GJ = 10 therms
1 MWh    = 3.412142 MMBtu
1 GJ     = 0.947817 MMBtu
1 therm  = 0.1 MMBtu = 105.5056 MJ
```

**Volume to energy depends on gas quality:**

```
1 Mcf  ≈ 1.037 MMBtu    (US pipeline average — varies 1.00–1.10 with heating value)
1 m3   ≈ 0.03531 Mcf
1 MMcf = 1,000 Mcf      1 Bcf = 1,000 MMcf = 1,000,000 Mcf
```

The trap: **US gas is priced per MMBtu but volumed in Mcf**, and people treat them as
1:1. That is a 3.7% error before gas quality is considered.

### LNG

```
1 tonne LNG ≈ 52.0 MMBtu   (typical; 48–54 depending on composition)
1 tonne LNG ≈ 1.38 m3 of liquid ≈ 1,380 m3 of regasified gas
1 cargo     ≈ 65,000–75,000 tonnes (standard 155,000–174,000 m3 vessel)
```

Use these for scale, not for settlement. Real cargoes settle on measured heating value.

## Coal — the short ton trap

```
1 short ton  = 0.907185 metric tonnes    (2,000 lb)
1 long ton   = 1.016047 metric tonnes    (2,240 lb)
1 metric tonne = 1.10231 short tons
```

**US coal benchmarks (PRB, CAPP, Illinois Basin) quote short tons. Newcastle and API2
quote metric tonnes.** Comparing them directly overstates US prices by 10.2%. This is the
single most common coal pricing error.

Energy content varies enormously and must not be assumed:

| Coal                                | ≈ MMBtu per short ton |
| ----------------------------------- | --------------------- |
| Powder River Basin (sub-bituminous) | 17.0                  |
| Illinois Basin                      | 22.0                  |
| Central Appalachian                 | 24.8                  |
| Newcastle (thermal, 6000 kcal/kg)   | 24.0 per **tonne**    |

## Crude oil energy content

```
1 barrel of crude ≈ 5.8 MMBtu   (US convention; 5.6–6.1 by grade)
1 tonne of crude  ≈ 42–45 GJ
1 barrel of oil equivalent (boe) = 5.8 MMBtu = 6,000 cf of gas (approx)
```

`boe` conversions are a **pricing convention, not physics.** The 6:1 energy ratio has
diverged wildly from the price ratio; never use boe to compare economic value.

## Normalising prices across benchmarks

To compare Brent ($/bbl), Dutch TTF (EUR/MWh) and Newcastle coal ($/tonne), convert all
three to a common energy basis — **$/MMBtu is the standard**:

```
Brent    $/bbl    -> $/MMBtu : divide by 5.8
TTF      EUR/MWh  -> $/MMBtu : x EURUSD, then / 3.412142
Coal     $/tonne  -> $/MMBtu : divide by (MMBtu per tonne for that grade)
Henry Hub is already $/MMBtu
```

Apply the FX rate **for the same date as the price**. Mixing a spot FX rate with a
historical commodity price is a common and invisible error.

## Sanity checks before returning an answer

1. **bbl/t outside 6.5–8.6?** Wrong density or an inverted ratio.
2. **Crude priced under $1/MMBtu or over $30/MMBtu?** Check the division direction.
3. **Converted mass exceeds volume x 1.0 t/m³?** Denser than water — crude never is.
4. **Short ton vs tonne**: if a US and a seaborne coal price look within 1% of each
   other, you probably forgot the 0.9072.
5. **State your assumptions.** Any volume↔mass answer without a stated density or API
   gravity is incomplete.

## Getting a live price to convert

Conversions usually accompany a real price. OilPriceAPI serves a **keyless** demo
endpoint, so an agent can fetch live figures without credentials:

```bash
curl https://api.oilpriceapi.com/v1/demo/prices
```

Returns current values for crude benchmarks, natural gas, refined products and coal, each
with its own `unit`, `currency` and source timestamp — the three fields you need to
convert correctly.

Discover commodity codes keyless at `https://api.oilpriceapi.com/v1/demo/commodities`,
read the authenticated catalog at `https://api.oilpriceapi.com/v1/commodities`,
or use the bundled OilPriceAPI MCP connector tools (`energy_get_price`, `energy_search_catalog`). See current plan
access and limits at <https://www.oilpriceapi.com/pricing> or sign up at
<https://www.oilpriceapi.com/auth/signup>.

Docs: <https://docs.oilpriceapi.com>

## Attribution

Conversion factors follow standard industry references (IEA unit converter, BP/Energy
Institute Statistical Review conventions, EIA). API gravity figures for named crudes are
typical assay values and vary by cargo — treat them as defaults to be overridden when the
user has an assay.
