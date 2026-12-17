# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T20:52:42.493885+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9121`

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

- `market_context_high->unknown_24h` score `951.2214` n `33` status `ready` deltaP `3.4722` edge `79.2453` maxDD `0.0`
- `news_risk_high->unknown_4h` score `876.6426` n `39` status `ready` deltaP `5.8748` edge `73.0216` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `648.7395` n `39` status `ready` deltaP `-4.2201` edge `54.0995` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `223.8855` n `38` status `ready` deltaP `-2.2224` edge `18.7214` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `193.2981` n `38` status `ready` deltaP `5.468` edge `16.0909` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `11.9614` n `33` status `ready` deltaP `22.0329` edge `0.9159` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `8.5822` n `33` status `ready` deltaP `20.1231` edge `0.6593` maxDD `-4.5951`
- `market_context_high->equity_24h` score `4.1168` n `33` status `ready` deltaP `19.2235` edge `0.3001` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.2037` n `33` status `ready` deltaP `34.1541` edge `0.2181` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.159` n `33` status `ready` deltaP `23.6585` edge `0.1473` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.6598` n `33` status `ready` deltaP `28.6932` edge `0.0549` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2193` n `38` status `ready` deltaP `25.3309` edge `0.0391` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.9767` n `39` status `ready` deltaP `26.2287` edge `0.1048` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.2487` n `38` status `ready` deltaP `15.104` edge `0.0258` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0487` n `39` status `ready` deltaP `17.4015` edge `0.006` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.827` n `38` status `ready` deltaP `10.791` edge `0.0744` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.7469` n `39` status `ready` deltaP `15.0876` edge `-0.0042` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.3783` n `39` status `ready` deltaP `9.3066` edge `0.0196` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1401` n `39` status `ready` deltaP `6.7289` edge `-0.0012` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0785` n `38` status `ready` deltaP `6.0654` edge `-0.0036` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
