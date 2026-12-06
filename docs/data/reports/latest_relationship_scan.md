# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T06:07:26.665377+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4371`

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

- `market_context_high->unknown_4h` score `966.8975` n `51` status `ready` deltaP `3.6585` edge `80.5504` maxDD `0.0`
- `market_context_high->unknown_1h` score `229.5122` n `51` status `ready` deltaP `3.8628` edge `19.1089` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.7795` n `51` status `ready` deltaP `70.8333` edge `5.2594` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `58.9336` n `51` status `ready` deltaP `66.3194` edge `4.469` maxDD `0.0`
- `market_context_high->equity_24h` score `28.8033` n `51` status `ready` deltaP `39.2361` edge `2.1387` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.6282` n `51` status `ready` deltaP `48.5802` edge `1.7038` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.6064` n `51` status `ready` deltaP `42.9191` edge `1.3222` maxDD `-3.2901`
- `news_risk_high->crypto_alt_4h` score `11.671` n `48` status `ready` deltaP `34.0955` edge `0.8353` maxDD `-5.8684`
- `news_risk_high->crypto_major_4h` score `9.3131` n `48` status `ready` deltaP `33.3841` edge `1.1061` maxDD `-9.1075`
- `market_context_high->equity_4h` score `7.9403` n `51` status `ready` deltaP `35.3181` edge `0.4541` maxDD `-1.229`
- `market_context_high->index_24h` score `6.5545` n `51` status `ready` deltaP `43.5764` edge `0.2557` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0366` n `51` status `ready` deltaP `39.4914` edge `0.603` maxDD `-3.3879`
- `news_risk_high->commodity_4h` score `3.0642` n `48` status `ready` deltaP `36.5854` edge `0.0357` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0105` n `48` status `ready` deltaP `36.2805` edge `0.0273` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.6215` n `57` status `ready` deltaP `9.9249` edge `0.2807` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.0809` n `51` status `ready` deltaP `20.9828` edge `0.0612` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8654` n `51` status `ready` deltaP `10.4409` edge `0.2899` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.4208` n `51` status `ready` deltaP `7.1328` edge `0.2311` maxDD `-5.387`
- `news_risk_high->crypto_alt_1h` score `1.2609` n `57` status `ready` deltaP `3.3144` edge `0.1793` maxDD `-6.039`
- `news_risk_high->metal_4h` score `0.8326` n `48` status `ready` deltaP `16.4126` edge `-0.0003` maxDD `-0.5118`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
