# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T20:37:27.284274+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8690`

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

- `market_context_high->fx_1h` score `-0.4141` n `115` status `ready` deltaP `1.7821` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4521` n `109` status `ready` deltaP `5.4441` edge `0.0255` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6259` n `115` status `ready` deltaP `-3.4001` edge `-0.0073` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.0814` n `115` status `ready` deltaP `5.4546` edge `0.0008` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.1147` n `115` status `ready` deltaP `-1.1546` edge `-0.0059` maxDD `-1.0103`
- `market_context_high->commodity_4h` score `-1.1408` n `115` status `ready` deltaP `3.5525` edge `-0.0178` maxDD `-0.4094`
- `market_context_high->index_1h` score `-1.3309` n `115` status `ready` deltaP `-7.8118` edge `-0.0073` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.5018` n `115` status `ready` deltaP `0.525` edge `-0.0029` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.0528` n `115` status `ready` deltaP `-8.9886` edge `-0.0074` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.3138` n `115` status `ready` deltaP `-6.2223` edge `-0.0885` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.0978` n `115` status `ready` deltaP `-13.2914` edge `-0.1117` maxDD `-7.748`
- `market_context_high->commodity_24h` score `-3.1497` n `109` status `ready` deltaP `-4.1571` edge `-0.1349` maxDD `-2.3222`
- `market_context_high->crypto_major_4h` score `-3.432` n `115` status `ready` deltaP `2.6485` edge `-0.1158` maxDD `-20.6814`
- `market_context_high->fx_24h` score `-3.4681` n `109` status `ready` deltaP `2.7937` edge `-0.0051` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-3.9144` n `115` status `ready` deltaP `-14.7618` edge `-0.0828` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.3589` n `115` status `ready` deltaP `-9.0094` edge `-0.0988` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.515` n `109` status `ready` deltaP `-21.3653` edge `-0.0817` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-5.5496` n `115` status `ready` deltaP `-1.1068` edge `-0.1464` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-19.6342` n `109` status `ready` deltaP `-25.3823` edge `-0.9322` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.4657` n `109` status `ready` deltaP `-22.5998` edge `-1.3211` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
