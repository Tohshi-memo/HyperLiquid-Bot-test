# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T03:22:28.391349+00:00`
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

- `market_context_high->unknown_24h` score `556.1507` n `31` status `ready` deltaP `2.0833` edge `46.332` maxDD `0.0`
- `market_context_high->unknown_4h` score `368.5819` n `33` status `ready` deltaP `1.3904` edge `30.7164` maxDD `-0.5073`
- `news_risk_high->crypto_major_24h` score `69.9152` n `46` status `ready` deltaP `50.6944` edge `5.4883` maxDD `0.0`
- `news_risk_high->unknown_1h` score `56.3414` n `46` status `ready` deltaP `3.2088` edge `4.6891` maxDD `-0.5632`
- `news_risk_high->crypto_alt_24h` score `50.2759` n `46` status `ready` deltaP `36.4583` edge `3.9466` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8443` n `31` status `ready` deltaP `43.2292` edge `2.1155` maxDD `0.0`
- `news_risk_high->equity_24h` score `16.2169` n `46` status `ready` deltaP `36.7075` edge `1.1239` maxDD `-0.7099`
- `market_context_high->crypto_major_4h` score `16.2082` n `33` status `ready` deltaP `43.0248` edge `1.0916` maxDD `-1.5535`
- `news_risk_high->crypto_major_4h` score `12.4484` n `46` status `ready` deltaP `33.868` edge `0.8505` maxDD `-2.1139`
- `news_risk_high->metal_24h` score `8.7976` n `46` status `ready` deltaP `60.3261` edge `0.3352` maxDD `-0.0059`
- `market_context_high->crypto_alt_24h` score `8.6199` n `31` status `ready` deltaP `33.2325` edge `0.5038` maxDD `-0.2287`
- `news_risk_high->commodity_24h` score `7.3322` n `46` status `ready` deltaP `40.7609` edge `0.3882` maxDD `-0.5806`
- `news_risk_high->crypto_alt_4h` score `6.6673` n `46` status `ready` deltaP `25.6694` edge `0.4641` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.5094` n `46` status `ready` deltaP `44.1803` edge `0.1694` maxDD `-0.0523`
- `market_context_high->crypto_alt_4h` score `5.075` n `33` status `ready` deltaP `23.1661` edge `0.3192` maxDD `-2.0577`
- `news_risk_high->commodity_4h` score `4.9451` n `46` status `ready` deltaP `51.6702` edge `0.0804` maxDD `-0.0221`
- `market_context_high->crypto_major_1h` score `2.8835` n `33` status `ready` deltaP `10.0073` edge `0.2038` maxDD `-1.0848`
- `market_context_high->index_24h` score `2.8194` n `31` status `ready` deltaP `20.5477` edge `0.1367` maxDD `-0.432`
- `news_risk_high->fx_4h` score `2.6389` n `46` status `ready` deltaP `33.1058` edge `0.0173` maxDD `-0.1146`
- `market_context_high->fx_24h` score `2.4909` n `31` status `ready` deltaP `29.4299` edge `0.038` maxDD `-0.1297`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
