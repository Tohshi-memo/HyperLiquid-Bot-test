# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T05:52:28.626035+00:00`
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

- `market_context_high->unknown_4h` score `966.9539` n `51` status `ready` deltaP `3.6585` edge `80.5551` maxDD `0.0`
- `market_context_high->unknown_1h` score `229.4318` n `51` status `ready` deltaP `3.7131` edge `19.1032` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.732` n `51` status `ready` deltaP `70.6597` edge `5.2566` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.8933` n `51` status `ready` deltaP `66.1458` edge `4.4668` maxDD `0.0`
- `market_context_high->equity_24h` score `28.7498` n `51` status `ready` deltaP `39.0625` edge `2.1354` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.68` n `51` status `ready` deltaP `48.7327` edge `1.7071` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.6244` n `51` status `ready` deltaP `42.9191` edge `1.3237` maxDD `-3.2901`
- `news_risk_high->crypto_alt_4h` score `11.1907` n `48` status `ready` deltaP `34.0955` edge `0.8168` maxDD `-7.2572`
- `news_risk_high->crypto_major_4h` score `8.7248` n `48` status `ready` deltaP `31.4533` edge `1.0646` maxDD `-10.7908`
- `market_context_high->equity_4h` score `7.9645` n `51` status `ready` deltaP `35.4705` edge `0.4551` maxDD `-1.229`
- `market_context_high->index_24h` score `6.5334` n `51` status `ready` deltaP `43.4028` edge `0.2551` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0366` n `51` status `ready` deltaP `39.4914` edge `0.603` maxDD `-3.3879`
- `news_risk_high->fx_4h` score `3.0129` n `48` status `ready` deltaP `36.2805` edge `0.0275` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `2.8869` n `48` status `ready` deltaP `34.6545` edge `0.0338` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.4493` n `58` status `ready` deltaP `8.9872` edge `0.2726` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.0943` n `51` status `ready` deltaP `21.1352` edge `0.0613` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8685` n `51` status `ready` deltaP `10.4409` edge `0.2903` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4231` n `51` status `ready` deltaP `7.1328` edge `0.2314` maxDD `-5.387`
- `news_risk_high->crypto_alt_1h` score `1.0911` n `58` status `ready` deltaP `2.4675` edge `0.1708` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.6831` n `58` status `ready` deltaP `11.1656` edge `0.0094` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
