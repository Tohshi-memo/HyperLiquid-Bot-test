# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T05:22:27.885004+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4403`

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

- `market_context_high->unknown_4h` score `967.2911` n `51` status `ready` deltaP `3.6585` edge `80.5832` maxDD `0.0`
- `market_context_high->unknown_1h` score `230.1938` n `51` status `ready` deltaP `3.7131` edge `19.1667` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.6094` n `51` status `ready` deltaP `70.3125` edge `5.2487` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.7995` n `51` status `ready` deltaP `65.7986` edge `4.4613` maxDD `0.0`
- `market_context_high->equity_24h` score `28.6392` n `51` status `ready` deltaP `38.7153` edge `2.1285` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.7871` n `51` status `ready` deltaP `49.0376` edge `1.714` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.6544` n `51` status `ready` deltaP `42.9191` edge `1.3262` maxDD `-3.2901`
- `news_risk_high->crypto_alt_4h` score `10.3611` n `48` status `ready` deltaP `34.0955` edge `0.7847` maxDD `-9.5529`
- `market_context_high->equity_4h` score `7.9947` n `51` status `ready` deltaP `35.6229` edge `0.4566` maxDD `-1.229`
- `news_risk_high->crypto_major_4h` score `7.5041` n `48` status `ready` deltaP `27.5915` edge `0.9762` maxDD `-13.5132`
- `market_context_high->index_24h` score `6.4912` n `51` status `ready` deltaP `43.0556` edge `0.2539` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0343` n `51` status `ready` deltaP `39.4914` edge `0.6027` maxDD `-3.3879`
- `news_risk_high->fx_4h` score `3.0093` n `48` status `ready` deltaP `36.2805` edge `0.0272` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `2.413` n `48` status `ready` deltaP `30.7927` edge `0.0297` maxDD `-0.3787`
- `news_risk_high->crypto_major_1h` score `2.373` n `60` status `ready` deltaP `8.7225` edge `0.268` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.1211` n `51` status `ready` deltaP `21.4401` edge `0.0615` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8444` n `51` status `ready` deltaP `10.2912` edge `0.2882` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4231` n `51` status `ready` deltaP `7.1328` edge `0.2314` maxDD `-5.387`
- `news_risk_high->crypto_alt_1h` score `0.7628` n `60` status `ready` deltaP `0.8583` edge `0.1625` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.5111` n `60` status `ready` deltaP `9.2116` edge `0.0081` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
