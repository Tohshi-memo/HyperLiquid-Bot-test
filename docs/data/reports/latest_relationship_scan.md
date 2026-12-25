# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-25T06:37:31.974716+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `11170`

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

- `market_context_high->metal_24h` score `-0.0914` n `140` status `ready` deltaP `8.3957` edge `0.0442` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.3272` n `140` status `ready` deltaP `4.7477` edge `0.0051` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.5036` n `140` status `ready` deltaP `1.3473` edge `-0.0012` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.5368` n `140` status `ready` deltaP `9.314` edge `0.0` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.688` n `140` status `ready` deltaP `-0.5988` edge `-0.0022` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.9318` n `140` status `ready` deltaP `1.06` edge `0.0068` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-0.9519` n `140` status `ready` deltaP `-1.0052` edge `-0.0088` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1787` n `140` status `ready` deltaP `-6.633` edge `0.0008` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.2643` n `140` status `ready` deltaP `-2.0822` edge `0.0039` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.6645` n `140` status `ready` deltaP `-0.1816` edge `-0.0032` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.7439` n `140` status `ready` deltaP `-10.0522` edge `-0.0275` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.9821` n `140` status `ready` deltaP `-5.586` edge `-0.0299` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-3.5927` n `140` status `ready` deltaP `2.5125` edge `-0.17` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.7021` n `140` status `ready` deltaP `1.1536` edge `-0.1309` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-3.869` n `140` status `ready` deltaP `-0.9272` edge `-0.0144` maxDD `-5.4803`
- `market_context_high->equity_24h` score `-3.9119` n `140` status `ready` deltaP `-1.7146` edge `0.0396` maxDD `-23.0422`
- `market_context_high->crypto_alt_1h` score `-4.8807` n `140` status `ready` deltaP `-7.3268` edge `-0.0911` maxDD `-14.6755`
- `market_context_high->commodity_24h` score `-5.0271` n `140` status `ready` deltaP `-5.1498` edge `-0.1028` maxDD `-26.2565`
- `market_context_high->crypto_major_1h` score `-5.7143` n `140` status `ready` deltaP `-6.7151` edge `-0.1165` maxDD `-15.5275`
- `market_context_high->crypto_major_24h` score `-18.8125` n `140` status `ready` deltaP `-16.3469` edge `-0.9464` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
