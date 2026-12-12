# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T17:22:29.270926+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10416`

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

- `market_context_high->unknown_24h` score `904.6782` n `33` status `ready` deltaP `2.2569` edge `75.3748` maxDD `0.0`
- `market_context_high->unknown_4h` score `338.2267` n `36` status `ready` deltaP `3.6246` edge `28.1719` maxDD `-0.5073`
- `news_risk_high->unknown_1h` score `102.2455` n `43` status `ready` deltaP `4.8496` edge `8.5035` maxDD `-0.5632`
- `news_risk_high->crypto_major_24h` score `69.6996` n `43` status `ready` deltaP `48.0903` edge `5.4877` maxDD `0.0`
- `news_risk_high->crypto_alt_24h` score `50.64` n `43` status `ready` deltaP `36.2847` edge `3.9781` maxDD `0.0`
- `market_context_high->equity_24h` score `27.8145` n `33` status `ready` deltaP `40.4514` edge `2.0482` maxDD `0.0`
- `news_risk_high->equity_24h` score `14.4979` n `43` status `ready` deltaP `33.4747` edge `1.0022` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `13.504` n `36` status `ready` deltaP `34.773` edge `0.9227` maxDD `-1.668`
- `market_context_high->crypto_alt_24h` score `11.5232` n `33` status `ready` deltaP `33.2544` edge `0.7456` maxDD `-0.2287`
- `news_risk_high->crypto_major_4h` score `10.4537` n `43` status `ready` deltaP `29.605` edge `0.7127` maxDD `-2.1139`
- `news_risk_high->commodity_24h` score `8.8267` n `43` status `ready` deltaP `48.7928` edge `0.4592` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `8.3855` n `43` status `ready` deltaP `58.2647` edge `0.3146` maxDD `-0.0059`
- `market_context_high->crypto_alt_4h` score `5.1546` n `36` status `ready` deltaP `25.7961` edge `0.3083` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `5.1334` n `43` status `ready` deltaP `53.694` edge `0.0826` maxDD `-0.0221`
- `news_risk_high->crypto_alt_4h` score `5.0887` n `43` status `ready` deltaP `24.7625` edge `0.3386` maxDD `-3.0365`
- `news_risk_high->index_24h` score `4.7713` n `43` status `ready` deltaP `38.2994` edge `0.1471` maxDD `-0.0523`
- `market_context_high->fx_24h` score `2.8157` n `33` status `ready` deltaP `34.2645` edge `0.0434` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `2.8065` n `43` status `ready` deltaP `35.1709` edge `0.0175` maxDD `-0.1146`
- `market_context_high->index_24h` score `2.3878` n `33` status `ready` deltaP `16.3826` edge `0.1285` maxDD `-0.432`
- `market_context_high->metal_4h` score `2.0043` n `36` status `ready` deltaP `16.7005` edge `0.0763` maxDD `-0.3158`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
