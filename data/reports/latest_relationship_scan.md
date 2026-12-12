# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T05:52:28.159599+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9725`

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

- `market_context_high->unknown_24h` score `735.9635` n `33` status `ready` deltaP `2.0833` edge `61.3164` maxDD `0.0`
- `market_context_high->unknown_4h` score `369.6955` n `33` status `ready` deltaP `2.3051` edge `30.8031` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.9546` n `46` status `ready` deltaP `50.3472` edge `5.4939` maxDD `0.0`
- `news_risk_high->unknown_1h` score `57.7357` n `46` status `ready` deltaP `3.8076` edge `4.8013` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.1051` n `46` status `ready` deltaP `35.7639` edge `3.937` maxDD `0.0`
- `market_context_high->equity_24h` score `28.1871` n `33` status `ready` deltaP `42.7083` edge `2.0642` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.299` n `33` status `ready` deltaP `42.7199` edge `1.1012` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.7768` n `46` status `ready` deltaP `36.1866` edge `1.0907` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.5392` n `46` status `ready` deltaP `33.5631` edge `0.8601` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.5111` n `46` status `ready` deltaP `58.59` edge `0.3229` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.1216` n `33` status `ready` deltaP `32.7336` edge `0.4656` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.7159` n `46` status `ready` deltaP `42.497` edge `0.4086` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.7623` n `46` status `ready` deltaP `25.8219` edge `0.471` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.3033` n `46` status `ready` deltaP `42.4442` edge `0.1638` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.17` n `33` status `ready` deltaP `23.3186` edge `0.3261` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.0801` n `46` status `ready` deltaP `53.0421` edge `0.0825` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.9411` n `33` status `ready` deltaP `9.8576` edge `0.2096` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.8621` n `33` status `ready` deltaP `20.3757` edge `0.1414` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.5243` n `46` status `ready` deltaP `31.7338` edge `0.0169` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3108` n `46` status `ready` deltaP `10.1211` edge `0.2535` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
