# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T20:37:25.552768+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10644`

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

- `news_risk_high->unknown_4h` score `769.5482` n `37` status `ready` deltaP `0.8446` edge `64.1306` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `501.459` n `52` status `ready` deltaP `2.2569` edge `41.7732` maxDD `0.0`
- `market_context_high->unknown_4h` score `196.6352` n `57` status `ready` deltaP `4.4956` edge `16.3668` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `52.9654` n `57` status `ready` deltaP `3.3959` edge `4.3982` maxDD `-0.231`
- `market_context_high->equity_24h` score `16.2131` n `52` status `ready` deltaP `31.4236` edge `1.1416` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.9784` n `52` status `ready` deltaP `30.6624` edge `0.9865` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.4854` n `52` status `ready` deltaP `16.8135` edge `0.675` maxDD `-16.7312`
- `market_context_high->metal_24h` score `3.1555` n `52` status `ready` deltaP `21.8216` edge `0.1645` maxDD `-1.0949`
- `market_context_high->crypto_alt_4h` score `2.8099` n `57` status `ready` deltaP `12.2406` edge `0.239` maxDD `-3.5821`
- `market_context_high->index_24h` score `2.6032` n `52` status `ready` deltaP `23.6645` edge `0.0979` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `1.9749` n `57` status `ready` deltaP `6.7502` edge `0.4737` maxDD `-13.5743`
- `news_risk_high->metal_4h` score `1.9643` n `37` status `ready` deltaP `25.3708` edge `0.0287` maxDD `-0.0649`
- `market_context_high->metal_4h` score `1.7316` n `57` status `ready` deltaP `16.3618` edge `0.06` maxDD `-0.3158`
- `market_context_high->fx_4h` score `1.5878` n `57` status `ready` deltaP `21.7025` edge `0.0188` maxDD `-0.1598`
- `market_context_high->crypto_alt_1h` score `1.5239` n `57` status `ready` deltaP `12.9425` edge `0.0833` maxDD `-2.0741`
- `market_context_high->fx_24h` score `1.199` n `52` status `ready` deltaP `25.2004` edge `0.0229` maxDD `-0.3081`
- `news_risk_high->commodity_4h` score `1.037` n `37` status `ready` deltaP `16.859` edge `0.0537` maxDD `-0.3182`
- `market_context_high->crypto_major_1h` score `0.6778` n `57` status `ready` deltaP `4.0446` edge `0.1278` maxDD `-2.4297`
- `news_risk_high->fx_4h` score `0.5631` n `37` status `ready` deltaP `15.5859` edge `0.0029` maxDD `-0.1029`
- `market_context_high->commodity_1h` score `0.4321` n `57` status `ready` deltaP `14.0745` edge `0.0019` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
