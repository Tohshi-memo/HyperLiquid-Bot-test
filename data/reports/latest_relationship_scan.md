# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T17:37:29.484519+00:00`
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

- `news_risk_high->unknown_4h` score `968.2773` n `39` status `ready` deltaP `8.9236` edge `80.6375` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `568.8798` n `36` status `ready` deltaP `3.4722` edge `47.3835` maxDD `0.0`
- `news_risk_high->unknown_24h` score `271.1163` n `39` status `ready` deltaP `-4.2201` edge `22.6309` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `266.7565` n `36` status `ready` deltaP `5.9381` edge `22.2093` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.2195` n `39` status `ready` deltaP `9.7843` edge `4.3035` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.3616` n `36` status `ready` deltaP `19.9653` edge `0.6297` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.1996` n `36` status `ready` deltaP `13.7153` edge `0.45` maxDD `-6.9842`
- `market_context_high->crypto_alt_1h` score `2.9206` n `36` status `ready` deltaP `29.8736` edge `0.0653` maxDD `-0.6858`
- `market_context_high->equity_24h` score `2.786` n `36` status `ready` deltaP `20.1389` edge `0.1831` maxDD `-5.1486`
- `market_context_high->index_24h` score `2.6341` n `36` status `ready` deltaP `29.1666` edge `0.0496` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.4536` n `36` status `ready` deltaP `21.007` edge `0.1021` maxDD `-1.348`
- `market_context_high->metal_24h` score `1.978` n `36` status `ready` deltaP `17.1875` edge `0.0921` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3878` n `36` status `ready` deltaP `16.3673` edge `0.0283` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2861` n `39` status `ready` deltaP `19.2034` edge `0.0133` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.1208` n `36` status `ready` deltaP `8.977` edge `0.0657` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9525` n `39` status `ready` deltaP `16.3345` edge `0.0051` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.7177` n `39` status `ready` deltaP `20.1523` edge `-0.0161` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2678` n `39` status `ready` deltaP `8.675` edge `0.0022` maxDD `-0.056`
- `market_context_high->equity_4h` score `0.03` n `36` status `ready` deltaP `-10.4336` edge `0.147` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.1259` n `39` status `ready` deltaP `4.2762` edge `-0.0115` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
