# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T12:52:43.921148+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8274`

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

- `market_context_high->metal_24h` score `0.2808` n `103` status `ready` deltaP `8.33` edge `0.059` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4066` n `109` status `ready` deltaP `1.8252` edge `-0.003` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.5124` n `109` status `ready` deltaP `-2.5545` edge `-0.0022` maxDD `-0.3836`
- `market_context_high->metal_1h` score `-0.5143` n `109` status `ready` deltaP `1.3761` edge `0.0002` maxDD `-0.6911`
- `market_context_high->commodity_4h` score `-0.655` n `109` status `ready` deltaP `7.3604` edge `-0.0027` maxDD `-0.4094`
- `market_context_high->index_1h` score `-0.7312` n `109` status `ready` deltaP `-5.6639` edge `-0.0051` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.8596` n `109` status `ready` deltaP `2.1355` edge `0.0013` maxDD `-1.7265`
- `market_context_high->fx_4h` score `-1.2907` n `109` status `ready` deltaP `3.0642` edge `-0.0007` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3191` n `109` status `ready` deltaP `-9.1618` edge `-0.0043` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.7576` n `109` status `ready` deltaP `-3.5296` edge `-0.0669` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.366` n `103` status `ready` deltaP `-6.4017` edge `-0.1608` maxDD `-2.3222`
- `market_context_high->equity_1h` score `-3.111` n `109` status `ready` deltaP `-12.7575` edge `-0.0615` maxDD `-3.6825`
- `market_context_high->equity_4h` score `-3.1315` n `109` status `ready` deltaP `-14.3586` edge `-0.1089` maxDD `-7.748`
- `market_context_high->crypto_major_1h` score `-3.3447` n `109` status `ready` deltaP `-6.4124` edge `-0.0826` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.5697` n `103` status `ready` deltaP `2.0041` edge `-0.0083` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0404` n `109` status `ready` deltaP `-3.3607` edge `-0.1879` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4541` n `103` status `ready` deltaP `-20.83` edge `-0.0802` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.1228` n `109` status `ready` deltaP `0.3174` edge `-0.1705` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.8312` n `103` status `ready` deltaP `-27.6649` edge `-0.9334` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.0291` n `103` status `ready` deltaP `-19.9282` edge `-1.2057` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
