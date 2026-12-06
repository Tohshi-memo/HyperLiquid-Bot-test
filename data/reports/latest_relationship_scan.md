# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T20:37:37.282179+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `64`

- Symbol pattern count: `5875`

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

- `market_context_high->unknown_4h` score `750.6927` n `36` status `ready` deltaP `3.9634` edge `62.5313` maxDD `0.0`
- `market_context_high->unknown_1h` score `232.2482` n `36` status `ready` deltaP `2.5282` edge `19.3458` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `61.8179` n `36` status `ready` deltaP `67.7083` edge `4.7001` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `54.9783` n `36` status `ready` deltaP `62.6736` edge `4.1637` maxDD `0.0`
- `market_context_high->equity_24h` score `30.506` n `36` status `ready` deltaP `41.3194` edge `2.2667` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `25.4229` n `36` status `ready` deltaP `53.1673` edge `1.7692` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `20.212` n `36` status `ready` deltaP `49.0854` edge `1.3571` maxDD `0.0`
- `news_risk_high->crypto_major_4h` score `14.6426` n `53` status `ready` deltaP `33.3036` edge `1.0614` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.9719` n `53` status `ready` deltaP `30.2175` edge `0.7925` maxDD `-3.0365`
- `market_context_high->commodity_24h` score `10.0912` n `36` status `ready` deltaP `26.5625` edge `0.7562` maxDD `-3.3879`
- `market_context_high->equity_4h` score `7.8564` n `36` status `ready` deltaP `37.1273` edge `0.416` maxDD `-0.0388`
- `market_context_high->index_24h` score `6.8381` n `36` status `ready` deltaP `47.9167` edge `0.2504` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `6.1953` n `36` status `ready` deltaP `18.5296` edge `0.4608` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4139` n `36` status `ready` deltaP `16.4338` edge `0.3894` maxDD `-1.8238`
- `news_risk_high->fx_4h` score `3.2592` n `53` status `ready` deltaP `39.4789` edge `0.0267` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1799` n `53` status `ready` deltaP `38.1069` edge `0.0352` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.6287` n `53` status `ready` deltaP `11.2445` edge `0.2725` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `2.3741` n `36` status `ready` deltaP `19.8679` edge `0.1083` maxDD `-1.0997`
- `market_context_high->index_4h` score `1.7935` n `36` status `ready` deltaP `18.1402` edge `0.0562` maxDD `-0.214`
- `news_risk_high->crypto_alt_1h` score `1.3778` n `53` status `ready` deltaP `5.3751` edge `0.1753` maxDD `-6.039`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
