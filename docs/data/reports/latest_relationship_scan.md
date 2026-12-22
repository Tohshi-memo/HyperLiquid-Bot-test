# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T17:37:42.056765+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8365`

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

- `market_context_high->metal_24h` score `0.2244` n `103` status `ready` deltaP `8.33` edge `0.0543` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.4021` n `115` status `ready` deltaP `1.9318` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->commodity_1h` score `-0.6462` n `115` status `ready` deltaP `-3.6995` edge `-0.0079` maxDD `-0.6889`
- `market_context_high->metal_4h` score `-0.8155` n `109` status `ready` deltaP `2.7453` edge `0.0029` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.9901` n `109` status `ready` deltaP `5.2263` edge `-0.0164` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.1171` n `115` status `ready` deltaP `-1.1546` edge `-0.0061` maxDD `-1.0103`
- `market_context_high->fx_4h` score `-1.1555` n `109` status `ready` deltaP `4.5886` edge `0.0004` maxDD `-0.516`
- `market_context_high->index_1h` score `-1.3261` n `115` status `ready` deltaP `-7.8118` edge `-0.0069` maxDD `-0.4556`
- `market_context_high->index_4h` score `-1.361` n `109` status `ready` deltaP `-9.7715` edge `-0.0056` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.31` n `115` status `ready` deltaP `-6.0726` edge `-0.089` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-2.4932` n `103` status `ready` deltaP `-6.4017` edge `-0.1771` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.0148` n `109` status `ready` deltaP `-13.7489` edge `-0.098` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.6559` n `103` status `ready` deltaP `1.136` edge `-0.0097` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-3.84` n `115` status `ready` deltaP `-14.4624` edge `-0.0786` maxDD `-6.2655`
- `market_context_high->crypto_alt_4h` score `-3.8622` n `109` status `ready` deltaP `-1.9887` edge `-0.1742` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.352` n `103` status `ready` deltaP `-20.4828` edge `-0.074` maxDD `-1.5022`
- `market_context_high->crypto_major_1h` score `-4.3542` n `115` status `ready` deltaP `-8.8597` edge `-0.0994` maxDD `-10.0172`
- `market_context_high->crypto_major_4h` score `-5.7717` n `109` status `ready` deltaP `1.8418` edge `-0.1514` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-18.367` n `103` status `ready` deltaP `-24.8871` edge `-0.8299` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.5011` n `103` status `ready` deltaP `-20.2754` edge `-1.2639` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
