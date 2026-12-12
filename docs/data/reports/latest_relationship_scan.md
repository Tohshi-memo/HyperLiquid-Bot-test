# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T19:37:26.774378+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10452`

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

- `market_context_high->unknown_24h` score `917.6394` n `33` status `ready` deltaP `2.2569` edge `76.4549` maxDD `0.0`
- `market_context_high->unknown_4h` score `274.5403` n `45` status `ready` deltaP `4.1802` edge `22.861` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `157.4105` n `34` status `ready` deltaP `3.4519` edge `13.1099` maxDD `-0.5632`
- `news_risk_high->unknown_24h` score `106.8582` n `34` status `ready` deltaP `2.2569` edge `8.8898` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `69.1644` n `34` status `ready` deltaP `48.0903` edge `5.4431` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `49.4323` n `34` status `ready` deltaP `37.6736` edge `3.8682` maxDD `0.0`
- `market_context_high->equity_24h` score `28.0809` n `33` status `ready` deltaP `40.4514` edge `2.0704` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `13.0588` n `34` status `ready` deltaP `35.0341` edge `0.8936` maxDD `-2.1139`
- `news_risk_high->equity_24h` score `12.9461` n `34` status `ready` deltaP `31.6279` edge `0.8852` maxDD `-0.7099`
- `market_context_high->crypto_alt_24h` score `12.6832` n `33` status `ready` deltaP `34.6433` edge `0.833` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `8.4485` n `34` status `ready` deltaP `44.1993` edge `0.4583` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3614` n `34` status `ready` deltaP `57.6491` edge `0.3167` maxDD `-0.0059`
- `market_context_high->crypto_major_4h` score `6.9471` n `45` status `ready` deltaP `17.9099` edge `0.5959` maxDD `-7.2434`
- `news_risk_high->commodity_4h` score `5.0303` n `34` status `ready` deltaP `51.9997` edge `0.0853` maxDD `-0.0221`
- `news_risk_high->index_24h` score `4.8675` n `34` status `ready` deltaP `39.2463` edge `0.1488` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `4.1051` n `45` status `ready` deltaP `19.8916` edge `0.2602` maxDD `-2.0577`
- `news_risk_high->crypto_major_1h` score `3.4353` n `34` status `ready` deltaP `15.5513` edge `0.2804` maxDD `-5.8243`
- `market_context_high->fx_24h` score `2.9527` n `33` status `ready` deltaP `35.827` edge `0.0444` maxDD `-0.3081`
- `market_context_high->crypto_major_24h` score `2.8949` n `33` status `ready` deltaP `14.757` edge `0.3895` maxDD `-16.7312`
- `market_context_high->index_24h` score `2.5404` n `33` status `ready` deltaP `17.9451` edge `0.1308` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
