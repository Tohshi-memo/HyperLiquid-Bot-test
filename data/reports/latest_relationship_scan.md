# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T21:22:32.467735+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `9816`

## Conditions

- `news_risk_high`: News Risk is elevated.
- `macro_risk_high`: Macro Risk is elevated.
- `risk_on_high`: Risk-On score is elevated.
- `market_context_high`: Market Context is supportive.
- `polymarket_volume_spike`: Polymarket 24h volume z-score is elevated.
- `flow_alert_high`: Flow Alert score is elevated.
- `news_and_polymarket`: News Risk and Polymarket volume spike happen together.
- `risk_on_and_context`: Risk-On and Market Context are both supportive.
- `macro_and_flow`: Macro Risk and Flow Alert are elevated together.

## Top Patterns

- `market_context_high->commodity_24h` score `2.6817` n `50` status `ready` deltaP `32.8651` edge `0.0475` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.525` n `50` status `ready` deltaP `18.5952` edge `-0.0144` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.1689` n `100` status `ready` deltaP `9.4802` edge `0.0161` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.1984` n `100` status `ready` deltaP `1.9521` edge `0.0075` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6297` n `100` status `ready` deltaP `-0.8982` edge `-0.0038` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8515` n `100` status `ready` deltaP `3.1368` edge `-0.0028` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9816` n `100` status `ready` deltaP `-0.4491` edge `-0.0035` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-1.3018` n `50` status `ready` deltaP `-15.308` edge `0.0249` maxDD `-2.1795`
- `market_context_high->crypto_alt_1h` score `-1.3422` n `100` status `ready` deltaP `-2.0` edge `-0.0564` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.4073` n `100` status `ready` deltaP `-10.7356` edge `-0.0058` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.6065` n `100` status `ready` deltaP `-11.497` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->metal_4h` score `-2.0383` n `100` status `ready` deltaP `-5.6717` edge `-0.0063` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5368` n `100` status `ready` deltaP `-2.8982` edge `-0.0615` maxDD `-7.1131`
- `market_context_high->index_24h` score `-2.8107` n `50` status `ready` deltaP `-28.0554` edge `-0.0287` maxDD `-0.9025`
- `market_context_high->equity_1h` score `-3.2526` n `100` status `ready` deltaP `-14.4431` edge `-0.0662` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.4574` n `100` status `ready` deltaP `-17.4073` edge `-0.1225` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.2557` n `100` status `ready` deltaP `-6.2796` edge `-0.201` maxDD `-18.2189`
- `market_context_high->crypto_major_24h` score `-5.4681` n `50` status `ready` deltaP `0.0761` edge `-0.4102` maxDD `-18.6415`
- `market_context_high->crypto_major_4h` score `-6.0369` n `100` status `ready` deltaP `0.6565` edge `-0.1656` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-10.7371` n `50` status `ready` deltaP `-38.1869` edge `-0.7707` maxDD `-15.7682`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
