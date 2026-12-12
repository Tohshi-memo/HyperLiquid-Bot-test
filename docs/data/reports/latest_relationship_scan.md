# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T08:22:25.260505+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10004`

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

- `market_context_high->unknown_24h` score `787.4099` n `33` status `ready` deltaP `2.0833` edge `65.6036` maxDD `0.0`
- `market_context_high->unknown_4h` score `379.4659` n `33` status `ready` deltaP `3.2197` edge `31.6112` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.4588` n `46` status `ready` deltaP `48.7847` edge `5.463` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.526` n `46` status `ready` deltaP `4.5561` edge `4.6955` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.6525` n `46` status `ready` deltaP `34.2014` edge `3.9097` maxDD `0.0`
- `market_context_high->equity_24h` score `27.567` n `33` status `ready` deltaP `40.9722` edge `2.0241` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `15.906` n `33` status `ready` deltaP `41.3479` edge `1.0776` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.1568` n `46` status `ready` deltaP `34.4505` edge `1.0506` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.1462` n `46` status `ready` deltaP `32.1911` edge `0.8365` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.2853` n `46` status `ready` deltaP `57.0275` edge `0.3145` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `8.0504` n `46` status `ready` deltaP `44.2331` edge `0.4249` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.669` n `33` status `ready` deltaP `31.1711` edge `0.4383` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.5965` n `46` status `ready` deltaP `25.6694` edge `0.4582` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.2114` n `46` status `ready` deltaP `54.4141` edge `0.0843` maxDD `-0.0221`
- `news_risk_high->index_24h` score `5.0816` n `46` status `ready` deltaP `40.708` edge `0.1569` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.0042` n `33` status `ready` deltaP `23.1661` edge `0.3133` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9903` n `33` status `ready` deltaP `10.0073` edge `0.2127` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.6404` n `33` status `ready` deltaP `18.6395` edge `0.1345` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4841` n `46` status `ready` deltaP `31.2765` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.36` n `46` status `ready` deltaP `10.2708` edge `0.2566` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
