# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-24T16:22:34.167670+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10539`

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

- `market_context_high->metal_1h` score `-0.275` n `140` status `ready` deltaP `5.6459` edge `0.0058` maxDD `-0.9622`
- `market_context_high->metal_24h` score `-0.3745` n `114` status `ready` deltaP `6.9719` edge `0.0301` maxDD `-3.6233`
- `market_context_high->index_1h` score `-0.534` n `140` status `ready` deltaP `0.7485` edge `-0.0011` maxDD `-0.7879`
- `market_context_high->commodity_4h` score `-0.6847` n `140` status `ready` deltaP `6.9643` edge `-0.0033` maxDD `-2.8067`
- `market_context_high->fx_1h` score `-0.7036` n `140` status `ready` deltaP `-0.7485` edge `-0.0025` maxDD `-0.4246`
- `market_context_high->metal_4h` score `-0.7156` n `140` status `ready` deltaP `4.3336` edge `0.0127` maxDD `-2.3332`
- `market_context_high->commodity_1h` score `-1.0734` n `140` status `ready` deltaP `-3.101` edge `-0.0104` maxDD `-2.19`
- `market_context_high->index_4h` score `-1.1175` n `140` status `ready` deltaP `-5.8014` edge `0.0031` maxDD `-0.9491`
- `market_context_high->fx_4h` score `-1.9154` n `140` status `ready` deltaP `-3.1533` edge `-0.0043` maxDD `-1.0771`
- `market_context_high->index_24h` score `-1.9363` n `114` status `ready` deltaP `-11.6594` edge `-0.0184` maxDD `-1.5022`
- `market_context_high->commodity_24h` score `-2.2238` n `114` status `ready` deltaP `2.1108` edge `-0.0689` maxDD `-12.7548`
- `market_context_high->equity_4h` score `-2.3966` n `140` status `ready` deltaP `-8.4582` edge `0.0064` maxDD `-12.5811`
- `market_context_high->crypto_major_4h` score `-2.8071` n `140` status `ready` deltaP `6.0845` edge `-0.0931` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-2.8478` n `140` status `ready` deltaP `-4.6878` edge `-0.0247` maxDD `-9.1761`
- `market_context_high->crypto_alt_4h` score `-3.3224` n `140` status `ready` deltaP `3.8197` edge `-0.1` maxDD `-22.1134`
- `market_context_high->fx_24h` score `-4.5313` n `114` status `ready` deltaP `-7.3008` edge `-0.0271` maxDD `-5.4803`
- `market_context_high->crypto_alt_1h` score `-4.8184` n `140` status `ready` deltaP `-6.4286` edge `-0.0919` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-5.465` n `140` status `ready` deltaP `-5.2181` edge `-0.1057` maxDD `-15.5275`
- `market_context_high->equity_24h` score `-6.8219` n `114` status `ready` deltaP `-12.2258` edge `-0.2634` maxDD `-23.0422`
- `market_context_high->crypto_major_24h` score `-35.5223` n `114` status `ready` deltaP `-26.2975` edge `-1.4284` maxDD `-87.8516`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
