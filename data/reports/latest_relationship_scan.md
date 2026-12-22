# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T06:37:30.682722+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8346`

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

- `market_context_high->metal_24h` score `0.174` n `103` status `ready` deltaP `8.33` edge `0.0501` maxDD `-2.2908`
- `market_context_high->commodity_4h` score `-0.2945` n `109` status `ready` deltaP `9.647` edge `0.0121` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.3901` n `109` status `ready` deltaP `-0.9078` edge `0.0025` maxDD `-0.3836`
- `market_context_high->fx_1h` score `-0.403` n `109` status `ready` deltaP `1.8252` edge `-0.0027` maxDD `-0.4438`
- `market_context_high->metal_1h` score `-0.54` n `109` status `ready` deltaP `1.0767` edge `-0.0011` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.8308` n `109` status `ready` deltaP `-7.4603` edge `-0.0059` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.9788` n `109` status `ready` deltaP `0.4587` edge `-0.0028` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.3091` n `109` status `ready` deltaP `2.7593` edge `-0.0002` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.4218` n `109` status `ready` deltaP `-10.6861` edge `-0.0073` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.8316` n `109` status `ready` deltaP `-4.1284` edge `-0.0724` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-1.9667` n `103` status `ready` deltaP `-3.9711` edge `-0.1258` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.2752` n `109` status `ready` deltaP `-13.9551` edge `-0.0672` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.449` n `109` status `ready` deltaP `-7.0112` edge `-0.0873` maxDD `-7.937`
- `market_context_high->equity_4h` score `-3.4732` n `109` status `ready` deltaP `-16.3403` edge `-0.1395` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5793` n `103` status `ready` deltaP `2.0041` edge `-0.0091` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.3355` n `109` status `ready` deltaP `-4.5802` edge `-0.2176` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.5633` n `103` status `ready` deltaP `-20.83` edge `-0.0893` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.7714` n `109` status `ready` deltaP `-1.0545` edge `-0.2154` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-21.7869` n `103` status `ready` deltaP `-22.5323` edge `-1.2855` maxDD `-89.9319`
- `market_context_high->equity_24h` score `-21.9053` n `103` status `ready` deltaP `-32.0051` edge `-1.0773` maxDD `-23.4483`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
