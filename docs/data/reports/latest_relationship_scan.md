# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T07:37:27.185735+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9958`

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

- `market_context_high->unknown_24h` score `771.7811` n `33` status `ready` deltaP `2.0833` edge `64.3012` maxDD `0.0`
- `market_context_high->unknown_4h` score `370.1729` n `33` status `ready` deltaP `3.0673` edge `30.8378` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.6234` n `46` status `ready` deltaP `49.1319` edge `5.4744` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.5104` n `46` status `ready` deltaP `4.4064` edge `4.6952` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `49.7883` n `46` status `ready` deltaP `34.5486` edge `3.9187` maxDD `0.0`
- `market_context_high->equity_24h` score `27.7646` n `33` status `ready` deltaP `41.4931` edge `2.0371` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.071` n `33` status `ready` deltaP `41.8053` edge `1.0883` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `15.3544` n `46` status `ready` deltaP `34.9714` edge `1.0636` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `12.3112` n `46` status `ready` deltaP `32.6485` edge `0.8472` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.3323` n `46` status `ready` deltaP `57.3747` edge `0.3161` maxDD `-0.0059`
- `news_risk_high->commodity_24h` score `7.9571` n `46` status `ready` deltaP `43.7123` edge `0.4206` maxDD `-0.5806`
- `market_context_high->crypto_alt_24h` score `7.8048` n `33` status `ready` deltaP `31.5183` edge `0.4473` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.6721` n `46` status `ready` deltaP `25.6694` edge `0.4645` maxDD `-3.0365`
- `news_risk_high->commodity_4h` score `5.1834` n `46` status `ready` deltaP `54.1092` edge `0.084` maxDD `-0.0221`
- `news_risk_high->index_24h` score `5.1497` n `46` status `ready` deltaP `41.2289` edge `0.1591` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.0798` n `33` status `ready` deltaP `23.1661` edge `0.3196` maxDD `-2.0577`
- `market_context_high->crypto_major_1h` score `2.9495` n `33` status `ready` deltaP `9.7079` edge `0.2113` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.7084` n `33` status `ready` deltaP `19.1604` edge `0.1367` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.4841` n `46` status `ready` deltaP `31.2765` edge `0.0166` maxDD `-0.1146`
- `news_risk_high->crypto_major_1h` score `2.3193` n `46` status `ready` deltaP `9.9714` edge `0.2552` maxDD `-8.2723`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
