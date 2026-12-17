# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T13:37:38.226999+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8838`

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

- `market_context_high->unknown_24h` score `945.147` n `33` status `ready` deltaP `3.4722` edge `78.7391` maxDD `0.0`
- `news_risk_high->unknown_4h` score `860.9124` n `39` status `ready` deltaP `4.5028` edge `71.7199` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `642.6651` n `39` status `ready` deltaP `-4.2201` edge `53.5933` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `308.1316` n `33` status `ready` deltaP `9.1648` edge `25.6228` maxDD `-0.1677`
- `market_context_high->unknown_1h` score `202.3351` n `35` status `ready` deltaP `3.8152` edge `16.855` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `16.5642` n `33` status `ready` deltaP `27.0676` edge `1.2659` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `14.3862` n `33` status `ready` deltaP `25.1579` edge `1.1094` maxDD `-4.5951`
- `market_context_high->equity_24h` score `8.6153` n `33` status `ready` deltaP `23.3902` edge `0.6472` maxDD `-5.1486`
- `market_context_high->metal_24h` score `4.208` n `33` status `ready` deltaP `27.6515` edge `0.2081` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `4.1254` n `33` status `ready` deltaP `39.1888` edge `0.3027` maxDD `-2.1381`
- `market_context_high->index_24h` score `3.2991` n `33` status `ready` deltaP `31.6446` edge `0.0885` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.8984` n `39` status `ready` deltaP `31.2634` edge `0.1894` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.7483` n `35` status `ready` deltaP `27.8785` edge `0.0662` maxDD `-0.8425`
- `news_risk_high->metal_4h` score `1.3122` n `39` status `ready` deltaP `18.8986` edge `0.0175` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `1.2913` n `33` status `ready` deltaP `16.9901` edge `0.0926` maxDD `-0.8915`
- `market_context_high->commodity_1h` score `1.2` n `35` status `ready` deltaP `20.8169` edge `0.0375` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1802` n `39` status `ready` deltaP `18.9259` edge `0.0068` maxDD `-0.1029`
- `market_context_high->metal_4h` score `0.5158` n `33` status `ready` deltaP `10.7401` edge `0.0239` maxDD `-0.6833`
- `news_risk_high->commodity_4h` score `0.4208` n `39` status `ready` deltaP `9.764` edge `0.022` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2927` n `39` status `ready` deltaP `8.8247` edge `0.0044` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
