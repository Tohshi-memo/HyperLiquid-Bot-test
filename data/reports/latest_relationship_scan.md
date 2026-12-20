# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-20T17:52:28.583290+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10088`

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

- `market_context_high->commodity_24h` score `3.3789` n `36` status `ready` deltaP `35.0694` edge `0.0909` maxDD `-1.45`
- `market_context_high->fx_24h` score `0.6081` n `36` status `ready` deltaP `20.6598` edge `-0.0175` maxDD `-1.048`
- `market_context_high->commodity_4h` score `-0.2395` n `100` status `ready` deltaP `8.2561` edge `0.0152` maxDD `-0.4094`
- `market_context_high->commodity_1h` score `-0.2498` n `100` status `ready` deltaP `1.0539` edge `0.0069` maxDD `-0.3427`
- `market_context_high->fx_1h` score `-0.6788` n `100` status `ready` deltaP `-1.497` edge `-0.0039` maxDD `-0.415`
- `market_context_high->fx_4h` score `-0.8459` n `100` status `ready` deltaP `3.2744` edge `-0.003` maxDD `-0.516`
- `market_context_high->metal_1h` score `-0.9564` n `100` status `ready` deltaP `-0.1497` edge `-0.0034` maxDD `-0.6911`
- `market_context_high->metal_24h` score `-1.0169` n `36` status `ready` deltaP `-15.2778` edge `0.061` maxDD `-2.1612`
- `market_context_high->crypto_alt_1h` score `-1.3453` n `100` status `ready` deltaP `-2.0` edge `-0.0568` maxDD `-4.8541`
- `market_context_high->index_4h` score `-1.3579` n `100` status `ready` deltaP `-9.8293` edge `-0.0055` maxDD `-0.5779`
- `market_context_high->index_1h` score `-1.6184` n `100` status `ready` deltaP `-11.6467` edge `-0.0066` maxDD `-0.3834`
- `market_context_high->index_24h` score `-1.8733` n `36` status `ready` deltaP `-19.9653` edge `-0.0014` maxDD `-0.7864`
- `market_context_high->metal_4h` score `-1.9753` n `100` status `ready` deltaP `-4.9146` edge `-0.0061` maxDD `-1.7265`
- `market_context_high->crypto_major_1h` score `-2.5296` n `100` status `ready` deltaP `-2.8982` edge `-0.0609` maxDD `-7.1131`
- `market_context_high->equity_1h` score `-3.2466` n `100` status `ready` deltaP `-14.4431` edge `-0.0657` maxDD `-3.3514`
- `market_context_high->equity_4h` score `-3.3352` n `100` status `ready` deltaP `-15.8963` edge `-0.1169` maxDD `-8.3768`
- `market_context_high->crypto_alt_4h` score `-4.1428` n `100` status `ready` deltaP `-5.2195` edge `-0.1936` maxDD `-18.2189`
- `market_context_high->crypto_major_4h` score `-5.6936` n `100` status `ready` deltaP `2.3232` edge `-0.1481` maxDD `-20.6814`
- `market_context_high->crypto_major_24h` score `-5.8803` n `36` status `ready` deltaP `-10.0695` edge `-0.3954` maxDD `-18.6415`
- `market_context_high->equity_24h` score `-7.165` n `36` status `ready` deltaP `-28.2986` edge `-0.4824` maxDD `-12.1364`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
