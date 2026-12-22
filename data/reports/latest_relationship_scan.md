# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-22T15:22:31.645063+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8250`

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

- `market_context_high->metal_24h` score `0.2868` n `103` status `ready` deltaP `8.33` edge `0.0595` maxDD `-2.2908`
- `market_context_high->fx_1h` score `-0.3814` n `109` status `ready` deltaP `2.1246` edge `-0.0029` maxDD `-0.4438`
- `market_context_high->commodity_1h` score `-0.4953` n `109` status `ready` deltaP `-2.1054` edge `-0.003` maxDD `-0.3836`
- `market_context_high->metal_1h` score `-0.5283` n `109` status `ready` deltaP `1.2264` edge `-0.0006` maxDD `-0.6911`
- `market_context_high->index_1h` score `-0.7405` n `109` status `ready` deltaP `-5.8136` edge `-0.0053` maxDD `-0.4036`
- `market_context_high->metal_4h` score `-0.8116` n `109` status `ready` deltaP `2.7453` edge `0.0034` maxDD `-1.7265`
- `market_context_high->commodity_4h` score `-0.8897` n `109` status `ready` deltaP `5.8361` edge `-0.0121` maxDD `-0.4094`
- `market_context_high->fx_4h` score `-1.2627` n `109` status `ready` deltaP `3.3691` edge `-0.0004` maxDD `-0.516`
- `market_context_high->index_4h` score `-1.3223` n `109` status `ready` deltaP `-9.1618` edge `-0.0047` maxDD `-0.6326`
- `market_context_high->crypto_alt_1h` score `-1.7856` n `109` status `ready` deltaP `-3.6793` edge `-0.0695` maxDD `-6.792`
- `market_context_high->commodity_24h` score `-2.4417` n `103` status `ready` deltaP `-6.4017` edge `-0.1705` maxDD `-2.3222`
- `market_context_high->equity_4h` score `-3.061` n `109` status `ready` deltaP `-14.0537` edge `-0.1019` maxDD `-7.748`
- `market_context_high->equity_1h` score `-3.1086` n `109` status `ready` deltaP `-12.7575` edge `-0.0613` maxDD `-3.6825`
- `market_context_high->crypto_major_1h` score `-3.4083` n `109` status `ready` deltaP `-6.7118` edge `-0.0859` maxDD `-7.937`
- `market_context_high->fx_24h` score `-3.621` n `103` status `ready` deltaP `1.4832` edge `-0.0091` maxDD `-5.5361`
- `market_context_high->crypto_alt_4h` score `-4.0292` n `109` status `ready` deltaP `-3.0558` edge `-0.1885` maxDD `-18.6158`
- `market_context_high->index_24h` score `-4.4085` n `103` status `ready` deltaP `-20.83` edge `-0.0764` maxDD `-1.5022`
- `market_context_high->crypto_major_4h` score `-6.1406` n `109` status `ready` deltaP `0.4699` edge `-0.173` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-19.0023` n `103` status `ready` deltaP `-25.9288` edge `-0.8759` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-21.2323` n `103` status `ready` deltaP `-20.1018` edge `-1.2306` maxDD `-89.9319`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
