# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T18:07:31.175663+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12549`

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

- `news_risk_high->unknown_24h` score `1052.7467` n `32` status `ready` deltaP `9.3588` edge `87.6665` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.8885` n `74` status `ready` deltaP `-3.2084` edge `1.7897` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.7002` n `32` status `ready` deltaP `43.8367` edge `0.1117` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2566` n `32` status `ready` deltaP `42.8076` edge `-0.014` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5816` n `32` status `ready` deltaP `32.7231` edge `0.0223` maxDD `-0.0254`
- `market_context_high->equity_24h` score `1.2883` n `120` status `ready` deltaP `12.1` edge `0.4018` maxDD `-17.009`
- `news_risk_high->metal_4h` score `1.1521` n `74` status `ready` deltaP `20.9294` edge `-0.0003` maxDD `-0.4576`
- `market_context_high->index_24h` score `0.9607` n `120` status `ready` deltaP `16.9858` edge `0.0365` maxDD `-1.2412`
- `news_risk_high->fx_4h` score `0.6623` n `74` status `ready` deltaP `16.3686` edge `0.004` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.575` n `120` status `ready` deltaP `11.1409` edge `0.0731` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.5647` n `74` status `ready` deltaP `10.6611` edge `0.0018` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1741` n `74` status `ready` deltaP `7.218` edge `-0.0022` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.2711` n `74` status `ready` deltaP `5.4014` edge `0.0278` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.278` n `74` status `ready` deltaP `-1.056` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->index_1h` score `-0.2821` n `129` status `ready` deltaP `5.1351` edge `0.0013` maxDD `-0.7365`
- `market_context_high->metal_1h` score `-0.284` n `129` status `ready` deltaP `5.3219` edge `0.0068` maxDD `-0.9622`
- `market_context_high->index_4h` score `-0.5315` n `120` status `ready` deltaP `3.8618` edge `0.0118` maxDD `-0.7887`
- `market_context_high->commodity_4h` score `-0.5792` n `120` status `ready` deltaP `8.9939` edge `-0.0033` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.6994` n `120` status `ready` deltaP `4.7357` edge `0.0121` maxDD `-2.3332`
- `news_risk_high->crypto_major_1h` score `-0.7026` n `74` status `ready` deltaP `1.8086` edge `-0.0071` maxDD `-5.2699`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
