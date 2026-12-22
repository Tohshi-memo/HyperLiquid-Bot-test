# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T21:52:34.566124+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8669`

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

- `market_context_high->fx_1h` score `-0.4033` n `115` status `ready` deltaP `1.9318` edge `-0.0029` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4749` n `109` status `ready` deltaP `5.4441` edge `0.0236` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6002` n `115` status `ready` deltaP `-2.951` edge `-0.007` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.0888` n `115` status `ready` deltaP `5.3022` edge `0.0012` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.1262` n `115` status `ready` deltaP `3.705` edge `-0.0176` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.1854` n `115` status `ready` deltaP `-1.9031` edge `-0.0068` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.4004` n `115` status `ready` deltaP `-8.5603` edge `-0.0081` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.5904` n `115` status `ready` deltaP `-0.2372` edge `-0.0052` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.1414` n `115` status `ready` deltaP `-9.7508` edge `-0.0097` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.4768` n `115` status `ready` deltaP `-6.9708` edge `-0.1044` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1329` n `109` status `ready` deltaP `-4.1571` edge `-0.1335` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.267` n `115` status `ready` deltaP `-14.0536` edge `-0.1283` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5508` n `109` status `ready` deltaP `1.9256` edge `-0.0062` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-3.8686` n `115` status `ready` deltaP `1.8863` edge `-0.1667` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-4.0558` n `115` status `ready` deltaP `-15.5103` edge `-0.0896` maxDD `-6.2655`
- `market_context_high->index_24h` score `-4.3999` n `109` status `ready` deltaP `-20.4973` edge `-0.0779` maxDD `-1.5022`
- `market_context_high->crypto_major_1h` score `-4.6924` n `115` status `ready` deltaP `-9.7579` edge `-0.1216` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-5.9993` n `115` status `ready` deltaP `-1.869` edge `-0.1788` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-19.0812` n `109` status `ready` deltaP `-24.5142` edge `-0.8919` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-23.0015` n `109` status `ready` deltaP `-23.4678` edge `-1.384` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
