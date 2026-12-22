# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T20:52:53.593466+00:00`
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

- `market_context_high->fx_1h` score `-0.4021` n `115` status `ready` deltaP `1.9318` edge `-0.0028` maxDD `-0.4869`
- `market_context_high->metal_24h` score `-0.4581` n `109` status `ready` deltaP `5.4441` edge `0.025` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.6181` n `115` status `ready` deltaP `-3.2504` edge `-0.0073` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-1.0936` n `115` status `ready` deltaP `5.3022` edge `0.0008` maxDD `-0.516`
- `market_context_high->metal_1h` score `-1.1279` n `115` status `ready` deltaP `-1.3043` edge `-0.006` maxDD `-1.0103`
- `market_context_high->commodity_4h` score `-1.1408` n `115` status `ready` deltaP `3.5525` edge `-0.0178` maxDD `-0.4094`
- `market_context_high->index_1h` score `-1.3441` n `115` status `ready` deltaP `-7.9615` edge `-0.0074` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.5188` n `115` status `ready` deltaP `0.3725` edge `-0.0033` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.0698` n `115` status `ready` deltaP `-9.1411` edge `-0.0078` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.3489` n `115` status `ready` deltaP `-6.372` edge `-0.092` maxDD `-9.3332`
- `market_context_high->equity_4h` score `-3.1221` n `115` status `ready` deltaP `-13.4438` edge `-0.1138` maxDD `-7.748`
- `market_context_high->commodity_24h` score `-3.1473` n `109` status `ready` deltaP `-4.1571` edge `-0.1347` maxDD `-2.3222`
- `market_context_high->fx_24h` score `-3.4844` n `109` status `ready` deltaP `2.6201` edge `-0.0053` maxDD `-5.5361`
- `market_context_high->crypto_major_4h` score `-3.5046` n `115` status `ready` deltaP `2.496` edge `-0.1241` maxDD `-20.6814`
- `market_context_high->equity_1h` score `-3.9347` n `115` status `ready` deltaP `-14.9115` edge `-0.0835` maxDD `-6.2655`
- `market_context_high->crypto_major_1h` score `-4.4297` n `115` status `ready` deltaP `-9.1591` edge `-0.1037` maxDD `-10.0172`
- `market_context_high->index_24h` score `-4.4939` n `109` status `ready` deltaP `-21.1917` edge `-0.0811` maxDD `-1.5022`
- `market_context_high->crypto_alt_4h` score `-5.6242` n `115` status `ready` deltaP `-1.2593` edge `-0.1516` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-19.5327` n `109` status `ready` deltaP `-25.2087` edge `-0.9249` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-22.5691` n `109` status `ready` deltaP `-22.7734` edge `-1.3332` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
