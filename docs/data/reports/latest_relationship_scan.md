# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T01:23:01.362667+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8981`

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

- `market_context_high->unknown_24h` score `887.3034` n `33` status `ready` deltaP `3.4722` edge `73.9188` maxDD `0.0`
- `news_risk_high->unknown_4h` score `886.5618` n `39` status `ready` deltaP `5.8748` edge `73.8482` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `584.8215` n `39` status `ready` deltaP `-4.2201` edge `48.773` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `233.8047` n `38` status `ready` deltaP `-2.2224` edge `19.548` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `212.7478` n `38` status `ready` deltaP `5.0189` edge `17.7147` maxDD `-0.5344`
- `news_risk_high->unknown_1h` score `12.3018` n `39` status `ready` deltaP `7.9879` edge `0.989` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `10.2618` n `33` status `ready` deltaP `21.3384` edge `0.7789` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.7083` n `33` status `ready` deltaP `17.519` edge `0.5205` maxDD `-4.5951`
- `market_context_high->equity_24h` score `3.2924` n `33` status `ready` deltaP `19.2235` edge `0.2314` maxDD `-5.1486`
- `market_context_high->metal_24h` score `3.0726` n `33` status `ready` deltaP `23.6585` edge `0.1401` maxDD `-1.6753`
- `market_context_high->commodity_24h` score `2.6582` n `33` status `ready` deltaP `31.0291` edge `0.169` maxDD `-2.1381`
- `market_context_high->index_24h` score `2.5734` n `33` status `ready` deltaP `28.6932` edge `0.0477` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2409` n `38` status `ready` deltaP `25.3309` edge `0.0409` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `1.4312` n `39` status `ready` deltaP `23.1037` edge `0.0557` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.1481` n `38` status `ready` deltaP `14.0561` edge `0.0244` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1339` n `39` status `ready` deltaP `18.3162` edge `0.007` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.6774` n `38` status `ready` deltaP `9.1142` edge `0.0664` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.6637` n `39` status `ready` deltaP `14.7827` edge `-0.0091` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.2287` n `39` status `ready` deltaP `7.6298` edge `0.0116` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1556` n `39` status `ready` deltaP `7.178` edge `-0.0022` maxDD `-0.056`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
