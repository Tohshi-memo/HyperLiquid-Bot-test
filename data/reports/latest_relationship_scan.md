# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T19:22:36.753560+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10014`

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

- `market_context_high->unknown_24h` score `462.8999` n `31` status `ready` deltaP `2.0833` edge `38.5611` maxDD `0.0`
- `market_context_high->unknown_4h` score `348.3487` n `33` status `ready` deltaP `1.3904` edge `29.0303` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `64.133` n `49` status `ready` deltaP `44.9193` edge `5.1566` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `49.5336` n `49` status `ready` deltaP `37.5` edge `3.8778` maxDD `0.0`
- `market_context_high->equity_24h` score `29.9845` n `31` status `ready` deltaP `44.7917` edge `2.2001` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `18.6729` n `33` status `ready` deltaP `45.7687` edge `1.2787` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.7459` n `49` status `ready` deltaP `38.6693` edge `1.1549` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.835` n `49` status `ready` deltaP `31.4211` edge `0.9136` maxDD `-3.2794`
- `news_risk_high->unknown_1h` score `12.6946` n `49` status `ready` deltaP `0.9684` edge `1.0668` maxDD `-0.5632`
- `market_context_high->crypto_alt_24h` score `10.832` n `31` status `ready` deltaP `34.2742` edge `0.6812` maxDD `-0.2287`
- `news_risk_high->metal_24h` score `9.2931` n `49` status `ready` deltaP `64.105` edge `0.3513` maxDD `-0.0059`
- `news_risk_high->crypto_alt_4h` score `8.9671` n `49` status `ready` deltaP `27.7625` edge `0.6418` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `7.1316` n `33` status `ready` deltaP `23.9283` edge `0.4855` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `5.8378` n `49` status `ready` deltaP `33.8861` edge `0.3095` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.3677` n `49` status `ready` deltaP `43.3992` edge `0.1722` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `4.2388` n `49` status `ready` deltaP `45.0131` edge `0.0721` maxDD `-0.183`
- `market_context_high->crypto_major_1h` score `3.7556` n `33` status `ready` deltaP `11.8037` edge `0.2645` maxDD `-1.0848`
- `market_context_high->index_24h` score `3.3837` n `31` status `ready` deltaP `25.756` edge `0.149` maxDD `-0.432`
- `market_context_high->metal_24h` score `2.8172` n `31` status `ready` deltaP `14.5329` edge `0.1849` maxDD `-1.0949`
- `news_risk_high->fx_4h` score `2.6472` n `49` status `ready` deltaP `32.9704` edge `0.0189` maxDD `-0.1146`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
