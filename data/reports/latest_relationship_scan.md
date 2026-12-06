# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T10:52:38.033971+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `56`

- Symbol pattern count: `4877`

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

- `market_context_high->unknown_4h` score `794.9645` n `36` status `ready` deltaP `4.1159` edge `66.2196` maxDD `0.0`
- `market_context_high->unknown_1h` score `262.2842` n `36` status `ready` deltaP `2.5282` edge `21.8488` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.592` n `36` status `ready` deltaP `72.5694` edge `5.2322` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `60.8075` n `36` status `ready` deltaP `67.7083` edge `4.6159` maxDD `0.0`
- `market_context_high->equity_24h` score `30.5612` n `36` status `ready` deltaP `41.3194` edge `2.2713` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `26.5018` n `36` status `ready` deltaP `55.149` edge `1.8459` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.0934` n `36` status `ready` deltaP `50.4573` edge `1.4214` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `15.7215` n `53` status `ready` deltaP `35.2853` edge `1.1381` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.8533` n `53` status `ready` deltaP `31.5894` edge `0.8568` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.4996` n `36` status `ready` deltaP `29.6875` edge `0.7694` maxDD `-3.3879`
- `market_context_high->equity_4h` score `8.3417` n `36` status `ready` deltaP `39.4139` edge `0.4412` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.636` n `36` status `ready` deltaP `46.875` edge `0.2405` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.2913` n `36` status `ready` deltaP `18.5296` edge `0.4688` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4248` n `36` status `ready` deltaP `16.1344` edge `0.3923` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.23` n `53` status `ready` deltaP `39.174` edge `0.0263` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.2077` n `53` status `ready` deltaP `38.2594` edge `0.0365` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.7247` n `53` status `ready` deltaP `11.2445` edge `0.2805` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.4019` n `36` status `ready` deltaP `20.0204` edge `0.1096` maxDD `-1.0997`
- `market_context_high->index_4h` score `2.0099` n `36` status `ready` deltaP `20.2744` edge `0.06` maxDD `-0.214`
- `news_risk_high->metal_4h` score `1.3895` n `53` status `ready` deltaP `21.4134` edge `0.008` maxDD `-0.1305`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
