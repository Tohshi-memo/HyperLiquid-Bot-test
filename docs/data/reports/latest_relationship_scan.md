# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T23:37:26.344379+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8688`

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
- `market_context_high->metal_24h` score `-0.4929` n `109` status `ready` deltaP `5.4441` edge `0.0221` maxDD `-2.9576`
- `market_context_high->commodity_1h` score `-0.5815` n `115` status `ready` deltaP `-2.6516` edge `-0.0066` maxDD `-0.6889`
- `market_context_high->fx_4h` score `-0.9843` n `115` status `ready` deltaP `6.3693` edge `0.0028` maxDD `-0.516`
- `market_context_high->commodity_4h` score `-1.0558` n `115` status `ready` deltaP `4.3147` edge `-0.0158` maxDD `-0.4094`
- `market_context_high->metal_1h` score `-1.2549` n `115` status `ready` deltaP `-2.6516` edge `-0.0076` maxDD `-1.0103`
- `market_context_high->index_1h` score `-1.4519` n `115` status `ready` deltaP `-9.1591` edge `-0.0084` maxDD `-0.4556`
- `market_context_high->metal_4h` score `-1.7261` n `115` status `ready` deltaP `-1.3043` edge `-0.0094` maxDD `-1.7265`
- `market_context_high->index_4h` score `-2.2313` n `115` status `ready` deltaP `-10.6655` edge `-0.0111` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-2.5594` n `115` status `ready` deltaP `-7.4199` edge `-0.112` maxDD `-9.3332`
- `market_context_high->commodity_24h` score `-3.1041` n `109` status `ready` deltaP `-4.1571` edge `-0.1311` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.4636` n `115` status `ready` deltaP `-15.1207` edge `-0.1464` maxDD `-7.748`
- `market_context_high->fx_24h` score `-3.6588` n `109` status `ready` deltaP `0.7104` edge `-0.0071` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-4.1481` n `115` status `ready` deltaP `-16.2588` edge `-0.0923` maxDD `-6.2655`
- `market_context_high->index_24h` score `-4.2223` n `109` status `ready` deltaP `-19.282` edge `-0.0712` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-4.5114` n `115` status `ready` deltaP `0.8192` edge `-0.242` maxDD `-20.6814`
- `market_context_high->crypto_major_1h` score `-4.8951` n `115` status `ready` deltaP `-10.5064` edge `-0.1335` maxDD `-10.0172`
- `market_context_high->crypto_alt_4h` score `-6.6493` n `115` status `ready` deltaP `-2.4788` edge `-0.2289` maxDD `-18.6948`
- `market_context_high->equity_24h` score `-18.2412` n `109` status `ready` deltaP `-23.2989` edge `-0.83` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-23.7807` n `109` status `ready` deltaP `-24.6831` edge `-1.4758` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
