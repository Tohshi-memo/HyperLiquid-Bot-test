# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T19:37:40.060755+00:00`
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

- `market_context_high->unknown_24h` score `960.9726` n `33` status `ready` deltaP `3.4722` edge `80.0579` maxDD `0.0`
- `news_risk_high->unknown_4h` score `878.7318` n `39` status `ready` deltaP `5.8748` edge `73.1957` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `658.4907` n `39` status `ready` deltaP `-4.2201` edge `54.9121` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `225.9747` n `38` status `ready` deltaP `-2.2224` edge `18.8955` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `187.2933` n `38` status `ready` deltaP `5.468` edge `15.5905` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `12.7388` n `33` status `ready` deltaP `22.9009` edge `0.9749` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `9.4868` n `33` status `ready` deltaP `20.9912` edge `0.7289` maxDD `-4.5951`
- `market_context_high->equity_24h` score `4.7466` n `33` status `ready` deltaP `20.0916` edge `0.3468` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.3643` n `33` status `ready` deltaP `35.0221` edge `0.2329` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.243` n `33` status `ready` deltaP `23.6585` edge `0.1543` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.709` n `33` status `ready` deltaP `28.6932` edge `0.059` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2828` n `38` status `ready` deltaP `25.6303` edge `0.0424` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `2.1373` n `39` status `ready` deltaP `27.0967` edge `0.1196` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.3194` n `38` status `ready` deltaP `15.8525` edge `0.0267` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0621` n `39` status `ready` deltaP `17.554` edge `0.0061` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.8806` n `38` status `ready` deltaP `11.4008` edge `0.0772` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.8594` n `39` status `ready` deltaP `15.8498` edge `0.0001` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.4318` n `39` status `ready` deltaP `9.9164` edge `0.0224` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1712` n `39` status `ready` deltaP `7.178` edge `-0.0002` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0698` n `38` status `ready` deltaP `6.2179` edge `-0.0035` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
