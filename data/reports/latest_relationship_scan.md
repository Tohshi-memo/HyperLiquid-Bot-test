# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T18:52:43.881066+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9234`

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

- `market_context_high->unknown_24h` score `909.8396` n `48` status `ready` deltaP `3.8194` edge `75.7945` maxDD `0.0`
- `news_risk_high->unknown_4h` score `759.8647` n `39` status `ready` deltaP `2.2162` edge `63.3145` maxDD `-0.2437`
- `market_context_high->unknown_4h` score `395.3311` n `48` status `ready` deltaP `9.9085` edge `32.8782` maxDD `0.0`
- `market_context_high->unknown_1h` score `162.4933` n `48` status `ready` deltaP `3.0689` edge `13.5277` maxDD `-0.231`
- `news_risk_high->unknown_24h` score `151.3593` n `39` status `ready` deltaP `-3.8729` edge `12.6488` maxDD `-0.1095`
- `market_context_high->crypto_alt_24h` score `15.6182` n `48` status `ready` deltaP `33.3333` edge `1.1453` maxDD `-2.2802`
- `market_context_high->equity_24h` score `9.9368` n `48` status `ready` deltaP `29.1666` edge `1.1653` maxDD `-5.197`
- `market_context_high->crypto_major_24h` score `6.7675` n `48` status `ready` deltaP `19.9652` edge `0.8128` maxDD `-4.5951`
- `news_risk_high->commodity_24h` score `4.1433` n `39` status `ready` deltaP `36.1245` edge `0.3166` maxDD `-0.4321`
- `market_context_high->fx_4h` score `2.5911` n `48` status `ready` deltaP `31.504` edge `0.0272` maxDD `-0.0372`
- `market_context_high->index_24h` score `2.237` n `48` status `ready` deltaP `31.25` edge `0.103` maxDD `-0.2963`
- `market_context_high->metal_24h` score `2.2334` n `48` status `ready` deltaP `23.6111` edge `0.1832` maxDD `-1.6753`
- `market_context_high->metal_4h` score `2.1828` n `48` status `ready` deltaP `19.3598` edge `0.0751` maxDD `-0.1143`
- `news_risk_high->metal_4h` score `1.8242` n `39` status `ready` deltaP `22.4047` edge `0.0368` maxDD `-0.0649`
- `market_context_high->fx_24h` score `1.51` n `48` status `ready` deltaP `20.3125` edge `0.0276` maxDD `-0.3081`
- `market_context_high->crypto_alt_1h` score `1.4208` n `48` status `ready` deltaP `14.3089` edge `0.0656` maxDD `-2.0741`
- `market_context_high->crypto_alt_4h` score `1.1052` n `48` status `ready` deltaP `7.2662` edge `0.1301` maxDD `-3.5821`
- `news_risk_high->fx_4h` score `1.0475` n `39` status `ready` deltaP `17.4015` edge `0.0059` maxDD `-0.1029`
- `news_risk_high->commodity_4h` score `0.8241` n `39` status `ready` deltaP `15.4042` edge `0.0361` maxDD `-0.3182`
- `market_context_high->fx_1h` score `0.7116` n `48` status `ready` deltaP `16.23` edge `0.0048` maxDD `-0.0747`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
