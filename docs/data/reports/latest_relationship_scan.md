# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T06:37:27.721744+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4379`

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

- `market_context_high->unknown_4h` score `973.2851` n `51` status `ready` deltaP `3.6585` edge `81.0827` maxDD `0.0`
- `market_context_high->unknown_1h` score `229.3022` n `51` status `ready` deltaP `3.8628` edge `19.0914` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.8972` n `51` status `ready` deltaP `71.1806` edge `5.2669` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.0273` n `51` status `ready` deltaP `66.6667` edge `4.4745` maxDD `0.0`
- `market_context_high->equity_24h` score `28.9259` n `51` status `ready` deltaP `39.5833` edge `2.1466` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `23.5222` n `51` status `ready` deltaP `48.2754` edge `1.697` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `18.562` n `51` status `ready` deltaP `42.9191` edge `1.3185` maxDD `-3.2901`
- `news_risk_high->crypto_major_4h` score `16.2418` n `48` status `ready` deltaP `37.246` edge `1.1915` maxDD `-5.2395`
- `news_risk_high->crypto_alt_4h` score `12.6086` n `48` status `ready` deltaP `34.0955` edge `0.8828` maxDD `-2.7508`
- `market_context_high->equity_4h` score `7.8847` n `51` status `ready` deltaP `35.0132` edge `0.4515` maxDD `-1.229`
- `market_context_high->index_24h` score `6.5991` n `51` status `ready` deltaP `43.9236` edge `0.2571` maxDD `0.0`
- `market_context_high->commodity_24h` score `6.0398` n `51` status `ready` deltaP `39.4914` edge `0.6034` maxDD `-3.3879`
- `news_risk_high->commodity_4h` score `3.4103` n `48` status `ready` deltaP `40.4472` edge `0.0388` maxDD `-0.2737`
- `news_risk_high->fx_4h` score `3.0105` n `48` status `ready` deltaP `36.2805` edge `0.0273` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.7459` n `55` status `ready` deltaP `10.2341` edge `0.289` maxDD `-8.2723`
- `market_context_high->index_4h` score `2.0529` n `51` status `ready` deltaP `20.6779` edge `0.0609` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.8802` n `51` status `ready` deltaP `10.5906` edge `0.2908` maxDD `-6.9613`
- `news_risk_high->crypto_alt_1h` score `1.5226` n `55` status `ready` deltaP `5.1007` edge `0.1892` maxDD `-6.039`
- `market_context_high->crypto_alt_1h` score `1.4247` n `51` status `ready` deltaP `7.1328` edge `0.2316` maxDD `-5.387`
- `news_risk_high->metal_4h` score `1.2571` n `48` status `ready` deltaP `20.2744` edge `0.0059` maxDD `-0.2379`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
