# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T23:07:30.558735+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10451`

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

- `market_context_high->metal_24h` score `0.1659` n `136` status `ready` deltaP `9.9469` edge `0.0553` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2867` n `140` status `ready` deltaP `5.3465` edge `0.0063` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5129` n `140` status `ready` deltaP `1.0479` edge `-0.0004` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5348` n `140` status `ready` deltaP `9.0984` edge `0.0017` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.6521` n `140` status `ready` deltaP `-0.1497` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7488` n `140` status `ready` deltaP `3.7238` edge `0.0125` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9737` n `140` status `ready` deltaP `-1.4543` edge `-0.0086` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1515` n `140` status `ready` deltaP `-6.2588` edge `0.0018` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.548` n `136` status `ready` deltaP `-5.6475` edge `-0.0087` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.8265` n `140` status `ready` deltaP `-2.0863` edge `-0.004` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.596` n `140` status `ready` deltaP `-9.068` edge `-0.0151` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.8275` n `140` status `ready` deltaP `-4.3884` edge `-0.025` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.0052` n `140` status `ready` deltaP `5.1698` edge `-0.1124` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.3089` n `140` status `ready` deltaP `3.21` edge `-0.0942` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.8424` n `136` status `ready` deltaP `-0.7148` edge `-0.0136` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.7188` n `140` status `ready` deltaP `-6.4286` edge `-0.0836` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-4.7662` n `136` status `ready` deltaP `-4.1463` edge `-0.1163` maxDD `-24.3688`
- `market_context_high->equity_24h` score `-5.0381` n `136` status `ready` deltaP `-3.0024` edge `-0.0962` maxDD `-23.0422`
- `market_context_high->crypto_major_1h` score `-5.4577` n `140` status `ready` deltaP `-5.6672` edge `-0.1021` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-20.03` n `136` status `ready` deltaP `-18.0556` edge `-1.0911` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
