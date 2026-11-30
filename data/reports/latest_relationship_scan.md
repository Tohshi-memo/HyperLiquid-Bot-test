# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T19:22:24.828014+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8516`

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

- `market_context_high->equity_24h` score `3.7664` n `80` status `ready` deltaP `15.0347` edge `0.2333` maxDD `-0.2397`
- `market_context_high->unknown_4h` score `3.6211` n `92` status `ready` deltaP `1.7895` edge `0.2965` maxDD `-0.2001`
- `market_context_high->commodity_24h` score `2.5504` n `80` status `ready` deltaP `28.8194` edge `0.0204` maxDD `0.0`
- `market_context_high->index_24h` score `0.8805` n `80` status `ready` deltaP `12.4306` edge `0.0432` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3142` n `96` status `ready` deltaP `9.6806` edge `-0.0002` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.2327` n `80` status `ready` deltaP `8.2292` edge `0.0039` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.6299` n `96` status `ready` deltaP `-4.1791` edge `-0.0025` maxDD `-0.6979`
- `market_context_high->metal_1h` score `-0.6523` n `96` status `ready` deltaP `-2.8256` edge `-0.0053` maxDD `-0.759`
- `market_context_high->index_1h` score `-0.6603` n `96` status `ready` deltaP `-4.4785` edge `-0.0036` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6827` n `92` status `ready` deltaP `-2.671` edge `0.0039` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9756` n `92` status `ready` deltaP `-0.8417` edge `-0.0089` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.3473` n `80` status `ready` deltaP `1.6667` edge `-0.0791` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.37` n `92` status `ready` deltaP `-4.4804` edge `0.0579` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.6083` n `92` status `ready` deltaP `-15.5223` edge `0.0318` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8413` n `92` status `ready` deltaP `-10.1802` edge `0.0066` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.1311` n `96` status `ready` deltaP `-6.724` edge `-0.0397` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-2.5915` n `92` status `ready` deltaP `4.0164` edge `0.1181` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-3.8047` n `96` status `ready` deltaP `-11.1652` edge `-0.0438` maxDD `-13.2394`
- `market_context_high->crypto_alt_1h` score `-5.5699` n `96` status `ready` deltaP `-14.5646` edge `-0.1107` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.0625` n `92` status `ready` deltaP `-13.2954` edge `-0.2739` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
