# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T18:07:39.157176+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9041`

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

- `market_context_high->unknown_24h` score `961.8354` n `33` status `ready` deltaP `3.4722` edge `80.1298` maxDD `0.0`
- `news_risk_high->unknown_4h` score `875.0524` n `39` status `ready` deltaP `5.7223` edge `72.8901` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.3535` n `39` status `ready` deltaP `-4.2201` edge `54.984` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `222.2953` n `38` status `ready` deltaP `-2.3749` edge `18.5899` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `186.0393` n `38` status `ready` deltaP `5.468` edge `15.486` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `13.7102` n `33` status `ready` deltaP `23.9426` edge `1.0489` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `10.6574` n `33` status `ready` deltaP `22.0329` edge `0.8195` maxDD `-4.5951`
- `market_context_high->equity_24h` score `5.4793` n `33` status `ready` deltaP `20.2652` edge `0.4067` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.5503` n `33` status `ready` deltaP `36.0638` edge `0.2498` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.4396` n `33` status `ready` deltaP `24.5265` edge `0.1649` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.7714` n `33` status `ready` deltaP `28.6932` edge `0.0642` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.3233` n `39` status `ready` deltaP `28.1384` edge `0.1365` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.2876` n `38` status `ready` deltaP `25.6303` edge `0.0428` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.3194` n `38` status `ready` deltaP `15.8525` edge `0.0267` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1449` n `39` status `ready` deltaP `18.4686` edge `0.0069` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.9878` n `39` status `ready` deltaP `16.7644` edge `0.0047` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9374` n `38` status `ready` deltaP `12.163` edge `0.0794` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.4886` n `39` status `ready` deltaP `10.6786` edge `0.0246` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2016` n `39` status `ready` deltaP `7.6271` edge `0.0007` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.016` n `38` status `ready` deltaP `7.1325` edge `-0.0027` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
