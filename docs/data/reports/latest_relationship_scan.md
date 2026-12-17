# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T17:52:28.323520+00:00`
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

- `market_context_high->unknown_24h` score `961.8798` n `33` status `ready` deltaP `3.4722` edge `80.1335` maxDD `0.0`
- `news_risk_high->unknown_4h` score `874.9958` n `39` status `ready` deltaP `5.5699` edge `72.8864` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `659.3979` n `39` status `ready` deltaP `-4.2201` edge `54.9877` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `222.2387` n `38` status `ready` deltaP `-2.5273` edge `18.5862` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `186.0657` n `38` status `ready` deltaP `5.6177` edge `15.4872` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `13.8765` n `33` status `ready` deltaP `24.1162` edge `1.0616` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `10.8801` n `33` status `ready` deltaP `22.2065` edge `0.8369` maxDD `-4.5951`
- `market_context_high->equity_24h` score `5.6372` n `33` status `ready` deltaP `20.4388` edge `0.4187` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.5812` n `33` status `ready` deltaP `36.2374` edge `0.2526` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.4811` n `33` status `ready` deltaP `24.7001` edge `0.1672` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.7846` n `33` status `ready` deltaP `28.6932` edge `0.0653` maxDD `-0.2963`
- `news_risk_high->commodity_24h` score `2.3541` n `39` status `ready` deltaP `28.312` edge `0.1393` maxDD `-0.4321`
- `market_context_high->crypto_alt_1h` score `2.3044` n `38` status `ready` deltaP `25.78` edge `0.0432` maxDD `-0.8425`
- `market_context_high->commodity_1h` score `1.3062` n `38` status `ready` deltaP `15.7028` edge `0.0266` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.1594` n `39` status `ready` deltaP `18.621` edge `0.0071` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `1.0108` n `39` status `ready` deltaP `16.9169` edge `0.0056` maxDD `-0.0649`
- `market_context_high->commodity_4h` score `0.9389` n `38` status `ready` deltaP `12.163` edge `0.0796` maxDD `-0.8915`
- `news_risk_high->commodity_4h` score `0.4902` n `39` status `ready` deltaP `10.6786` edge `0.0248` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.2133` n `39` status `ready` deltaP `7.7768` edge `0.0012` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0065` n `38` status `ready` deltaP `7.2849` edge `-0.0025` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
