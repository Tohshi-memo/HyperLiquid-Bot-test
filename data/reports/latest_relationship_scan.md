# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T18:22:30.182779+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12476`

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

- `news_risk_high->unknown_24h` score `1050.3064` n `32` status `ready` deltaP `9.1854` edge `87.4643` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8609` n `74` status `ready` deltaP `-3.2084` edge `1.7874` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.7153` n `32` status `ready` deltaP `44.01` edge `0.1118` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2554` n `32` status `ready` deltaP `42.8076` edge `-0.0141` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5666` n `32` status `ready` deltaP `32.5498` edge `0.0222` maxDD `-0.0254`
- `market_context_high->equity_24h` score `1.4565` n `119` status `ready` deltaP `12.6182` edge `0.4082` maxDD `-17.009`
- `news_risk_high->metal_4h` score `1.1643` n `74` status `ready` deltaP `21.0819` edge `-0.0003` maxDD `-0.4576`
- `market_context_high->index_24h` score `1.0564` n `119` status `ready` deltaP `17.497` edge `0.0369` maxDD `-1.2412`
- `news_risk_high->fx_4h` score `0.6623` n `74` status `ready` deltaP `16.3686` edge `0.004` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.6341` n `119` status `ready` deltaP `11.7152` edge `0.0742` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.5527` n `74` status `ready` deltaP `10.5114` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1741` n `74` status `ready` deltaP `7.218` edge `-0.0022` maxDD `-0.221`
- `market_context_high->metal_1h` score `-0.2585` n `128` status `ready` deltaP `5.7822` edge `0.007` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.2604` n `128` status `ready` deltaP `5.5529` edge `0.0013` maxDD `-0.7365`
- `news_risk_high->index_1h` score `-0.278` n `74` status `ready` deltaP `-1.056` edge `-0.0014` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.2781` n `74` status `ready` deltaP `5.4014` edge `0.0269` maxDD `-3.8849`
- `market_context_high->index_4h` score `-0.5323` n `120` status `ready` deltaP `3.8618` edge `0.0117` maxDD `-0.7887`
- `market_context_high->commodity_4h` score `-0.5784` n `120` status `ready` deltaP `8.9939` edge `-0.0032` maxDD `-2.8067`
- `news_risk_high->crypto_major_1h` score `-0.7229` n `74` status `ready` deltaP `1.6589` edge `-0.0087` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.7313` n `128` status `ready` deltaP `-1.0806` edge `-0.0026` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
