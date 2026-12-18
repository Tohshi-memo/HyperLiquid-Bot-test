# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T17:52:45.665199+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5667`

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

- `news_risk_high->unknown_4h` score `967.7505` n `39` status `ready` deltaP `8.9236` edge `80.5936` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `568.9369` n `36` status `ready` deltaP `3.6458` edge `47.3871` maxDD `0.0`
- `news_risk_high->unknown_24h` score `271.1734` n `39` status `ready` deltaP `-4.0465` edge `22.6345` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `266.7649` n `36` status `ready` deltaP `5.9381` edge `22.21` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.2279` n `39` status `ready` deltaP `9.7843` edge `4.3042` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.3393` n `36` status `ready` deltaP `19.7916` edge `0.629` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.2555` n `36` status `ready` deltaP `13.8889` edge `0.4535` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.8954` n `36` status `ready` deltaP `29.7239` edge `0.0642` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.7752` n `36` status `ready` deltaP `20.1389` edge `0.1822` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.6178` n `36` status `ready` deltaP `28.993` edge `0.0494` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.4301` n `36` status `ready` deltaP `20.8334` edge `0.1013` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.0003` n `36` status `ready` deltaP `17.3611` edge `0.0928` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3723` n `36` status `ready` deltaP `16.2176` edge `0.028` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2861` n `39` status `ready` deltaP `19.2034` edge `0.0133` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.1014` n `36` status `ready` deltaP `8.8245` edge `0.0651` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9671` n `39` status `ready` deltaP `16.4869` edge `0.0053` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.7024` n `39` status `ready` deltaP `19.9787` edge `-0.0169` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2686` n `39` status `ready` deltaP `8.675` edge `0.0023` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.0061` n `36` status `ready` deltaP `-10.5861` edge `0.1434` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.1385` n `39` status `ready` deltaP `4.1237` edge `-0.0121` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
