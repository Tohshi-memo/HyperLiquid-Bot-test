# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T05:37:27.410005+00:00`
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

- `market_context_high->unknown_4h` score `966.8687` n `51` status `ready` deltaP `3.6585` edge `80.548` maxDD `0.0`
- `market_context_high->unknown_1h` score `229.847` n `51` status `ready` deltaP `3.7131` edge `19.1378` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.6821` n `51` status `ready` deltaP `70.4861` edge `5.2536` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.8542` n `51` status `ready` deltaP `65.9722` edge `4.4647` maxDD `0.0`
- `market_context_high->equity_24h` score `28.6939` n `51` status `ready` deltaP `38.8889` edge `2.1319` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.7389` n `51` status `ready` deltaP `48.8851` edge `1.711` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.6436` n `51` status `ready` deltaP `42.9191` edge `1.3253` maxDD `-3.2901`
- `news_risk_high->crypto_alt_4h` score `10.7079` n `48` status `ready` deltaP `34.0955` edge `0.7967` maxDD `-8.534`
- `news_risk_high->crypto_major_4h` score `8.0462` n `48` status `ready` deltaP `29.5223` edge `1.0146` maxDD `-12.3879`
- `market_context_high->equity_4h` score `7.9899` n `51` status `ready` deltaP `35.6229` edge `0.4562` maxDD `-1.229`
- `market_context_high->index_24h` score `6.5123` n `51` status `ready` deltaP `43.2292` edge `0.2545` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0359` n `51` status `ready` deltaP `39.4914` edge `0.6029` maxDD `-3.3879`
- `news_risk_high->fx_4h` score `3.0117` n `48` status `ready` deltaP `36.2805` edge `0.0274` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `2.6521` n `48` status `ready` deltaP `32.7235` edge `0.0318` maxDD `-0.316`
- `news_risk_high->crypto_major_1h` score `2.3013` n `59` status `ready` deltaP `8.0813` edge `0.2663` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.1077` n `51` status `ready` deltaP `21.2877` edge `0.0614` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8623` n `51` status `ready` deltaP `10.4409` edge `0.2895` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4239` n `51` status `ready` deltaP `7.1328` edge `0.2315` maxDD `-5.387`
- `news_risk_high->crypto_alt_1h` score `0.9097` n `59` status `ready` deltaP `1.6492` edge `0.1653` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.594` n `59` status `ready` deltaP `10.172` edge `0.0086` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
