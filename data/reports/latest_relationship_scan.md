# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T18:52:32.730485+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8464`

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

- `market_context_high->equity_24h` score `4.0306` n `80` status `ready` deltaP `15.3819` edge `0.253` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.4782` n `80` status `ready` deltaP `28.4722` edge `0.0167` maxDD `0.0`
- `market_context_high->index_24h` score `0.9287` n `80` status `ready` deltaP `12.7778` edge `0.0449` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2743` n `94` status `ready` deltaP `8.9438` edge `-0.0004` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.264` n `80` status `ready` deltaP `7.8819` edge `0.0022` maxDD `-1.7545`
- `market_context_high->commodity_1h` score `-0.5141` n `94` status `ready` deltaP `-3.1596` edge `0.0014` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.586` n `94` status `ready` deltaP `-1.8283` edge `-0.0044` maxDD `-0.6834`
- `market_context_high->index_1h` score `-0.6026` n `94` status `ready` deltaP `-3.459` edge `-0.003` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.6827` n `92` status `ready` deltaP `-2.671` edge `0.0039` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.0012` n `92` status `ready` deltaP `-1.1466` edge `-0.009` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.327` n `80` status `ready` deltaP `1.6667` edge `-0.0765` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.37` n `92` status `ready` deltaP `-4.4804` edge `0.0579` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.6169` n `92` status `ready` deltaP `-15.5223` edge `0.0307` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8421` n `92` status `ready` deltaP `-10.1802` edge `0.0065` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.9907` n `94` status `ready` deltaP `-5.7045` edge `-0.0348` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-2.5704` n `92` status `ready` deltaP `4.0164` edge `0.1208` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-3.6462` n `94` status `ready` deltaP `-10.323` edge `-0.0362` maxDD `-13.2394`
- `market_context_high->crypto_alt_1h` score `-5.4922` n `94` status `ready` deltaP `-13.8776` edge `-0.1088` maxDD `-16.8423`
- `market_context_high->unknown_4h` score `-6.3017` n `92` status `ready` deltaP `1.7895` edge `-0.5304` maxDD `-0.2001`
- `market_context_high->crypto_alt_4h` score `-8.9968` n `92` status `ready` deltaP `-12.9905` edge `-0.2675` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
