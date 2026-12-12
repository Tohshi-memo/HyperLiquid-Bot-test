# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T21:07:30.869987+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9851`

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

- `market_context_high->unknown_24h` score `926.0394` n `33` status `ready` deltaP `2.2569` edge `77.1549` maxDD `0.0`
- `news_risk_high->unknown_24h` score `215.421` n `31` status `ready` deltaP `2.2569` edge `17.9367` maxDD `0.0`
- `market_context_high->unknown_4h` score `172.4412` n `51` status `ready` deltaP `4.4416` edge `14.351` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `157.2558` n `31` status `ready` deltaP `5.6741` edge `13.0822` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `68.0484` n `31` status `ready` deltaP `48.0903` edge `5.3501` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `48.6535` n `31` status `ready` deltaP `37.6736` edge `3.8033` maxDD `0.0`
- `news_risk_high->unknown_4h` score `35.8886` n `31` status `ready` deltaP `3.1766` edge `2.9745` maxDD `-0.0636`
- `market_context_high->equity_24h` score `28.2609` n `33` status `ready` deltaP `40.4514` edge `2.0854` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `13.8629` n `31` status `ready` deltaP `34.8102` edge `0.9621` maxDD `-2.1139`
- `market_context_high->crypto_alt_24h` score `13.3828` n `33` status `ready` deltaP `34.6433` edge `0.8913` maxDD `-0.2287`
- `news_risk_high->equity_24h` score `11.8854` n `31` status `ready` deltaP `30.774` edge `0.8025` maxDD `-0.7099`
- `news_risk_high->metal_24h` score `8.3339` n `31` status `ready` deltaP `57.3645` edge `0.3163` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `8.3149` n `31` status `ready` deltaP `42.3947` edge `0.4592` maxDD `-0.5806`
- `news_risk_high->commodity_4h` score `4.9791` n `31` status `ready` deltaP `51.4506` edge `0.0847` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8214` n `31` status `ready` deltaP `39.1353` edge `0.1457` maxDD `-0.0523`
- `market_context_high->crypto_major_24h` score `3.6485` n `33` status `ready` deltaP `14.757` edge `0.4523` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.3111` n `51` status `ready` deltaP `16.0569` edge `0.2196` maxDD `-2.0577`
- `news_risk_high->crypto_major_1h` score `3.1909` n `31` status `ready` deltaP `15.4964` edge `0.2604` maxDD `-5.8243`
- `market_context_high->fx_24h` score `3.0469` n `33` status `ready` deltaP `36.8687` edge `0.0453` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.5711` n `33` status `ready` deltaP `18.1187` edge `0.1322` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
