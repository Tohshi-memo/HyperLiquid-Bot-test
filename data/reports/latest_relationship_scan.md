# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-18T04:37:50.591184+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `8957`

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

- `news_risk_high->unknown_4h` score `915.1538` n `39` status `ready` deltaP `5.5699` edge `76.2329` maxDD `-0.2439`
- `market_context_high->unknown_24h` score `743.3718` n `32` status `ready` deltaP `3.4722` edge `61.9245` maxDD `0.0`
- `news_risk_high->unknown_24h` score `563.4195` n `39` status `ready` deltaP `-4.2201` edge `46.9895` maxDD `-0.1125`
- `market_context_high->unknown_1h` score `218.158` n `37` status `ready` deltaP `4.4425` edge `18.1694` maxDD `-0.5344`
- `market_context_high->unknown_4h` score `90.4529` n `37` status `ready` deltaP `-2.954` edge `7.6069` maxDD `-1.9569`
- `news_risk_high->unknown_1h` score `12.579` n `39` status `ready` deltaP `7.8382` edge `1.0131` maxDD `-0.7014`
- `market_context_high->crypto_alt_24h` score `9.8289` n `32` status `ready` deltaP `20.4861` edge `0.7485` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `6.7798` n `32` status `ready` deltaP `16.4931` edge `0.5333` maxDD `-4.5951`
- `market_context_high->commodity_24h` score `2.9854` n `32` status `ready` deltaP `32.9861` edge `0.1841` maxDD `-1.034`
- `market_context_high->equity_24h` score `2.9845` n `32` status `ready` deltaP `18.75` edge `0.2089` maxDD `-5.1486`
- `market_context_high->metal_24h` score `2.9551` n `32` status `ready` deltaP `23.0903` edge `0.1341` maxDD `-1.6753`
- `market_context_high->crypto_alt_1h` score `2.6038` n `37` status `ready` deltaP `27.023` edge `0.0579` maxDD `-0.6858`
- `market_context_high->index_24h` score `2.4848` n `32` status `ready` deltaP `28.125` edge `0.0441` maxDD `-0.2963`
- `market_context_high->commodity_1h` score `1.2568` n `37` status `ready` deltaP `14.8649` edge `0.0274` maxDD `-0.4077`
- `market_context_high->commodity_4h` score `1.2089` n `37` status `ready` deltaP `9.7644` edge `0.0711` maxDD `-0.5028`
- `news_risk_high->commodity_24h` score `1.1939` n `39` status `ready` deltaP `22.4092` edge `0.0299` maxDD `-0.4321`
- `news_risk_high->fx_4h` score `1.0609` n `39` status `ready` deltaP `17.554` edge `0.006` maxDD `-0.1029`
- `news_risk_high->metal_4h` score `0.8538` n `39` status `ready` deltaP `16.1547` edge `-0.0024` maxDD `-0.0649`
- `news_risk_high->metal_1h` score `0.1938` n `39` status `ready` deltaP `7.7768` edge `-0.0013` maxDD `-0.056`
- `news_risk_high->commodity_4h` score `0.1234` n `39` status `ready` deltaP `6.7152` edge `0.0042` maxDD `-0.3182`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
