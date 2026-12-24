# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T18:52:32.635684+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10529`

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

- `market_context_high->metal_24h` score `0.0334` n `124` status `ready` deltaP `9.0558` edge `0.0502` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.2174` n `140` status `ready` deltaP `6.5441` edge `0.0072` maxDD `-0.9622`
- `market_context_high->index_1h` score `-0.4709` n `140` status `ready` deltaP `1.7964` edge `0.0` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.639` n `140` status `ready` deltaP `7.5741` edge `-0.0015` maxDD `-2.8067`
- `market_context_high->metal_4h` score `-0.6739` n `140` status `ready` deltaP `4.7909` edge `0.015` maxDD `-2.3332`
- `market_context_high->fx_1h` score `-0.7275` n `140` status `ready` deltaP `-1.0479` edge `-0.0025` maxDD `-0.4246`
- `market_context_high->commodity_1h` score `-1.0531` n `140` status `ready` deltaP `-2.8016` edge `-0.0098` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1026` n `140` status `ready` deltaP `-5.649` edge `0.004` maxDD `-0.9491`
- `market_context_high->index_24h` score `-1.6485` n `124` status `ready` deltaP `-7.4149` edge `-0.0098` maxDD `-1.5022`
- `market_context_high->fx_4h` score `-1.9276` n `140` status `ready` deltaP `-3.3058` edge `-0.0043` maxDD `-1.0771`
- `market_context_high->equity_4h` score `-2.4028` n `140` status `ready` deltaP `-8.4582` edge `0.0056` maxDD `-12.5811`
- `market_context_high->equity_1h` score `-2.6788` n `140` status `ready` deltaP `-3.6399` edge `-0.0176` maxDD `-9.1761`
- `market_context_high->crypto_major_4h` score `-2.8682` n `140` status `ready` deltaP `5.7796` edge `-0.0989` maxDD `-17.9215`
- `market_context_high->crypto_alt_4h` score `-3.2912` n `140` status `ready` deltaP `3.8197` edge `-0.096` maxDD `-22.1134`
- `market_context_high->commodity_24h` score `-3.3676` n `124` status `ready` deltaP `-0.9185` edge `-0.0927` maxDD `-17.6335`
- `market_context_high->fx_24h` score `-4.1107` n `124` status `ready` deltaP `-3.2426` edge `-0.0191` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.5869` n `140` status `ready` deltaP `-5.6801` edge `-0.0776` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.2466` n `140` status `ready` deltaP `-4.769` edge `-0.0905` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-5.6452` n `124` status `ready` deltaP `-7.6277` edge `-0.1432` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-20.9253` n `124` status `ready` deltaP `-21.847` edge `-1.1806` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
