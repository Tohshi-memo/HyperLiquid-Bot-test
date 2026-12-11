# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-11T23:07:36.117209+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9052`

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

- `market_context_high->unknown_24h` score `509.2907` n `31` status `ready` deltaP `2.0833` edge `42.427` maxDD `0.0`
- `market_context_high->unknown_4h` score `365.5197` n `33` status `ready` deltaP `1.5429` edge `30.4602` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `61.8686` n `49` status `ready` deltaP `44.9193` edge `4.9679` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `46.9826` n `49` status `ready` deltaP `36.6319` edge `3.671` maxDD `0.0`
- `news_risk_high->unknown_1h` score `32.353` n `49` status `ready` deltaP `0.669` edge `2.707` maxDD `-0.5632`
- `market_context_high->equity_24h` score `29.3735` n `31` status `ready` deltaP `43.2292` edge `2.1596` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `16.3331` n `33` status `ready` deltaP `44.0918` edge `1.0949` maxDD `-1.5535`
- `news_risk_high->equity_24h` score `16.1349` n `49` status `ready` deltaP `37.1068` edge `1.1144` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `10.4952` n `49` status `ready` deltaP `29.7442` edge `0.7298` maxDD `-3.2794`
- `news_risk_high->metal_24h` score `9.0099` n `49` status `ready` deltaP `61.6745` edge `0.3439` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.281` n `31` status `ready` deltaP `33.4061` edge `0.4744` maxDD `-0.2287`
- `news_risk_high->crypto_alt_4h` score `6.4074` n `49` status `ready` deltaP `26.6955` edge `0.4356` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.2434` n `49` status `ready` deltaP `33.8861` edge `0.3433` maxDD `-0.5806`
- `news_risk_high->index_24h` score `5.0994` n `49` status `ready` deltaP `40.795` edge `0.1672` maxDD `-0.1373`
- `market_context_high->crypto_alt_4h` score `4.5718` n `33` status `ready` deltaP `22.8613` edge `0.2793` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.2604` n `49` status `ready` deltaP `45.0131` edge `0.0739` maxDD `-0.183`
- `market_context_high->index_24h` score `3.1153` n `31` status `ready` deltaP `23.1518` edge `0.144` maxDD `-0.432`
- `market_context_high->crypto_major_1h` score `2.9866` n `33` status `ready` deltaP `10.6061` edge `0.2084` maxDD `-1.0848`
- `news_risk_high->fx_4h` score `2.6071` n `49` status `ready` deltaP `32.5131` edge `0.0186` maxDD `-0.1146`
- `market_context_high->metal_24h` score `2.534` n `31` status `ready` deltaP `12.1024` edge `0.1775` maxDD `-1.0949`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
