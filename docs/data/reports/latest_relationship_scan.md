# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T17:22:31.577670+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5664`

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

- `news_risk_high->unknown_4h` score `968.8461` n `39` status `ready` deltaP `8.9236` edge `80.6849` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `574.7094` n `36` status `ready` deltaP `3.4722` edge `47.8693` maxDD `0.0`
- `news_risk_high->unknown_24h` score `276.9459` n `39` status `ready` deltaP `-4.2201` edge `23.1167` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `266.7697` n `36` status `ready` deltaP `5.9381` edge `22.2104` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.2327` n `39` status `ready` deltaP `9.7843` edge `4.3046` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.3465` n `36` status `ready` deltaP `19.7916` edge `0.6296` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.1293` n `36` status `ready` deltaP `13.5417` edge `0.4453` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.923` n `36` status `ready` deltaP `29.8736` edge `0.0655` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.798` n `36` status `ready` deltaP `20.1389` edge `0.1841` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.6504` n `36` status `ready` deltaP `29.3402` edge `0.0498` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.477` n `36` status `ready` deltaP `21.1806` edge `0.1029` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.9533` n `36` status `ready` deltaP `17.0138` edge `0.0912` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.389` n `36` status `ready` deltaP `16.3673` edge `0.0284` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2861` n `39` status `ready` deltaP `19.2034` edge `0.0133` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.1401` n `36` status `ready` deltaP `9.1294` edge `0.0663` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9379` n `39` status `ready` deltaP `16.182` edge `0.0049` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.733` n `39` status `ready` deltaP `20.3259` edge `-0.0153` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2662` n `39` status `ready` deltaP `8.675` edge `0.002` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.0636` n `36` status `ready` deltaP `-10.2812` edge `0.1503` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.1133` n `39` status `ready` deltaP `4.4286` edge `-0.0109` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
