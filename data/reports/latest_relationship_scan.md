# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T21:22:32.139776+00:00`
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

- `market_context_high->fx_1h` score `-0.4021` n `115` status `ready` deltaP `1.9318` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4689` n `109` status `ready` deltaP `5.4441` edge `0.0241` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6181` n `115` status `ready` deltaP `-3.2504` edge `-0.0073` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.0924` n `115` status `ready` deltaP `5.3022` edge `0.0009` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.1542` n `115` status `ready` deltaP `3.4001` edge `-0.0179` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.159` n `115` status `ready` deltaP `-1.6037` edge `-0.0066` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.374` n `115` status `ready` deltaP `-8.2609` edge `-0.0079` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.5564` n `115` status `ready` deltaP `0.0677` edge `-0.0044` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.1074` n `115` status `ready` deltaP `-9.4459` edge `-0.0089` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.4214` n `115` status `ready` deltaP `-6.6714` edge `-0.0993` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1413` n `109` status `ready` deltaP `-4.1571` edge `-0.1342` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.1957` n `115` status `ready` deltaP `-13.7487` edge `-0.1212` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.5182` n `109` status `ready` deltaP `2.2729` edge `-0.0058` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-3.6835` n `115` status `ready` deltaP `2.1911` edge `-0.145` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-3.9971` n `115` status `ready` deltaP `-15.2109` edge `-0.0867` maxDD `-6.2655`
- `market_context_high->index_24h` score `-4.4481` n `109` status `ready` deltaP `-20.8445` edge `-0.0796` maxDD `-1.5022`
- `market_context_high->crypto_major_1h` score `-4.5845` n `115` status `ready` deltaP `-9.4585` edge `-0.1146` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-5.8093` n `115` status `ready` deltaP `-1.5641` edge `-0.165` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-19.3106` n `109` status `ready` deltaP `-24.8614` edge `-0.9087` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.7829` n `109` status `ready` deltaP `-23.1206` edge `-1.3583` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
