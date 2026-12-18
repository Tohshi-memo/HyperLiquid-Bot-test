# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T21:22:53.440654+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5333`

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

- `news_risk_high->unknown_4h` score `963.9913` n `39` status `ready` deltaP `8.8983` edge `80.2805` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `571.5351` n `36` status `ready` deltaP `5.7192` edge `47.5898` maxDD `0.0`
- `news_risk_high->unknown_24h` score `273.7717` n `39` status `ready` deltaP `-1.9731` edge `22.8372` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `258.8508` n `37` status `ready` deltaP `6.9874` edge `21.5435` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `52.7474` n `39` status `ready` deltaP `10.3831` edge `4.3435` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `8.2341` n `36` status `ready` deltaP `19.016` edge `0.6254` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `5.8868` n `36` status `ready` deltaP `16.0504` edge `0.4917` maxDD `-6.9842`
- `market_context_high->equity_24h` score `2.6649` n `36` status `ready` deltaP `20.0799` edge `0.1734` maxDD `-5.1486`
- `market_context_high->crypto_alt_1h` score `2.6397` n `37` status `ready` deltaP `27.6218` edge `0.0569` maxDD `-0.6858`
- `market_context_high->index_24h` score `2.4741` n `36` status `ready` deltaP `27.5274` edge `0.0472` maxDD `-0.2963`
- `market_context_high->commodity_24h` score `2.2996` n `36` status `ready` deltaP `19.8922` edge `0.0967` maxDD `-1.348`
- `market_context_high->metal_24h` score `2.2969` n `36` status `ready` deltaP `19.7044` edge `0.1019` maxDD `-1.6814`
- `market_context_high->commodity_1h` score `1.3485` n `37` status `ready` deltaP `16.0706` edge `0.027` maxDD `-0.4077`
- `news_risk_high->metal_4h` score `1.2588` n `39` status `ready` deltaP `19.1313` edge `0.0115` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9889` n `36` status `ready` deltaP `7.8386` edge `0.0623` maxDD `-0.2387`
- `news_risk_high->fx_4h` score `0.9236` n `39` status `ready` deltaP `15.9583` edge `0.0052` maxDD `-0.1029`
- `news_risk_high->commodity_24h` score `0.6176` n `39` status `ready` deltaP `19.0375` edge `-0.0215` maxDD `-0.4321`
- `news_risk_high->metal_1h` score `0.2927` n `39` status `ready` deltaP `9.1241` edge `0.0024` maxDD `-0.056`
- `market_context_high->equity_4h` score `-0.1832` n `36` status `ready` deltaP `-11.2634` edge `0.1252` maxDD `-1.2215`
- `news_risk_high->commodity_4h` score `-0.2116` n `39` status `ready` deltaP `3.1378` edge `-0.0149` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
