# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T22:37:34.820839+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12086`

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

- `news_risk_high->unknown_24h` score `1013.4898` n `35` status `ready` deltaP `7.4523` edge `84.4078` maxDD `0.0`
- `news_risk_high->unknown_1h` score `19.5889` n `74` status `ready` deltaP `-3.2084` edge `1.6814` maxDD `-1.2083`
- `market_context_high->equity_24h` score `4.1688` n `102` status `ready` deltaP `21.4225` edge `0.5047` maxDD `-17.009`
- `news_risk_high->fx_24h` score `2.6216` n `35` status `ready` deltaP `33.1171` edge `0.023` maxDD `-0.0254`
- `news_risk_high->commodity_24h` score `2.537` n `35` status `ready` deltaP `38.4006` edge `0.0989` maxDD `-0.7049`
- `news_risk_high->metal_24h` score `2.4197` n `35` status `ready` deltaP `35.2761` edge `-0.0197` maxDD `-0.1065`
- `market_context_high->index_24h` score `1.9052` n `102` status `ready` deltaP `26.5674` edge `0.043` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.4295` n `102` status `ready` deltaP `18.3573` edge `0.0962` maxDD `-3.6233`
- `news_risk_high->metal_4h` score `1.2899` n `74` status `ready` deltaP `22.6063` edge `0.0` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7745` n `74` status `ready` deltaP `17.7406` edge `0.0042` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6257` n `74` status `ready` deltaP `11.4096` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.2216` n `74` status `ready` deltaP `8.1162` edge `-0.0021` maxDD `-0.221`
- `news_risk_high->crypto_alt_1h` score `-0.2033` n `74` status `ready` deltaP `6.0002` edge `0.0325` maxDD `-3.8849`
- `market_context_high->index_1h` score `-0.2774` n `125` status `ready` deltaP `5.2467` edge `0.0011` maxDD `-0.7315`
- `news_risk_high->index_1h` score `-0.278` n `74` status `ready` deltaP `-1.056` edge `-0.0014` maxDD `-0.1763`
- `market_context_high->metal_1h` score `-0.3889` n `125` status `ready` deltaP `3.3054` edge `0.0068` maxDD `-0.9622`
- `market_context_high->index_4h` score `-0.5753` n `113` status `ready` deltaP `0.4425` edge `0.0119` maxDD `-0.7552`
- `news_risk_high->crypto_major_1h` score `-0.5873` n `74` status `ready` deltaP `3.0062` edge `-0.0003` maxDD `-5.2699`
- `market_context_high->commodity_4h` score `-0.7385` n `113` status `ready` deltaP `6.2015` edge `-0.0051` maxDD `-2.8067`
- `news_risk_high->crypto_alt_4h` score `-0.7795` n `74` status `ready` deltaP `13.4023` edge `0.0485` maxDD `-13.0232`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
