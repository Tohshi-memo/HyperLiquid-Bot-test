# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-10T18:52:28.963057+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `10909`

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

- `market_context_high->unknown_24h` score `906.1458` n `31` status `ready` deltaP `3.2929` edge `75.4902` maxDD `0.0`
- `news_risk_high->unknown_24h` score `228.8562` n `49` status `ready` deltaP `3.2929` edge `19.0494` maxDD `0.0`
- `news_risk_high->crypto_major_24h` score `80.491` n `49` status `ready` deltaP `45.0041` edge `6.5192` maxDD `-7.9314`
- `news_risk_high->crypto_alt_24h` score `67.7971` n `49` status `ready` deltaP `38.6482` edge `5.3921` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `29.0955` n `31` status `ready` deltaP `35.4224` edge `2.1955` maxDD `-0.2287`
- `market_context_high->equity_24h` score `28.9287` n `31` status `ready` deltaP `45.7539` edge `2.1057` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.156` n `31` status `ready` deltaP `53.1202` edge `1.4922` maxDD `0.0`
- `market_context_high->crypto_major_24h` score `18.5069` n `31` status `ready` deltaP `15.6426` edge `1.6846` maxDD `-16.7312`
- `news_risk_high->unknown_1h` score `15.7808` n `49` status `ready` deltaP `1.8666` edge `1.318` maxDD `-0.5632`
- `news_risk_high->equity_24h` score `15.69` n `49` status `ready` deltaP `39.6315` edge `1.0605` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `13.9907` n `49` status `ready` deltaP `32.712` edge `1.0013` maxDD `-3.2794`
- `market_context_high->unknown_4h` score `12.8359` n `31` status `ready` deltaP `2.7103` edge `1.0621` maxDD `-0.5073`
- `news_risk_high->crypto_alt_4h` score `10.4233` n `49` status `ready` deltaP `29.0591` edge `0.7545` maxDD `-3.0365`
- `market_context_high->crypto_alt_4h` score `9.8559` n `31` status `ready` deltaP `30.1125` edge `0.6713` maxDD `-2.0577`
- `news_risk_high->commodity_24h` score `6.3251` n `49` status `ready` deltaP `37.2476` edge `0.3277` maxDD `-0.5806`
- `news_risk_high->metal_24h` score `5.2954` n `49` status `ready` deltaP `48.7391` edge `0.1206` maxDD `-0.0059`
- `news_risk_high->index_24h` score `5.1924` n `49` status `ready` deltaP `44.523` edge `0.1501` maxDD `-0.1373`
- `market_context_high->crypto_major_1h` score `4.7794` n `31` status `ready` deltaP `16.0131` edge `0.3202` maxDD `-0.9603`
- `news_risk_high->commodity_4h` score `4.0155` n `49` status `ready` deltaP `43.8574` edge `0.0612` maxDD `-0.183`
- `market_context_high->index_24h` score `3.2084` n `31` status `ready` deltaP `26.8798` edge `0.1269` maxDD `-0.432`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
