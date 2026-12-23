# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T10:22:42.805180+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10066`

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

- `market_context_high->metal_24h` score `0.0105` n `109` status `ready` deltaP `8.9163` edge `0.0409` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4398` n `123` status `ready` deltaP `1.5396` edge `-0.0024` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.6697` n `123` status `ready` deltaP `-3.723` edge `-0.0055` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.7293` n `123` status `ready` deltaP `3.8618` edge `-0.0075` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.3755` n `123` status `ready` deltaP `-3.6147` edge `-0.0089` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.4017` n `123` status `ready` deltaP `2.0833` edge `-0.0004` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.5835` n `123` status `ready` deltaP `-12.3476` edge `-0.013` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.8882` n `123` status `ready` deltaP `-11.275` edge `-0.0116` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.3825` n `109` status `ready` deltaP `-2.2474` edge `-0.0837` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-2.5214` n `123` status `ready` deltaP `-5.8435` edge `-0.0287` maxDD `-3.0638`
- `market_context_high->index_24h` score `-3.442` n `109` status `ready` deltaP `-14.0737` edge `-0.0409` maxDD `-1.5022`
- `market_context_high->crypto_alt_1h` score `-3.5303` n `123` status `ready` deltaP `-10.5472` edge `-0.1347` maxDD `-13.8071`
- `market_context_high->equity_4h` score `-4.0024` n `123` status `ready` deltaP `-15.8536` edge `-0.1458` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.1289` n `109` status `ready` deltaP `-3.4563` edge `-0.0185` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0961` n `123` status `ready` deltaP `-17.7559` edge `-0.1109` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.6493` n `123` status `ready` deltaP `-12.1732` edge `-0.164` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.7954` n `123` status `ready` deltaP `-6.1992` edge `-0.2569` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.8487` n `123` status `ready` deltaP `-3.811` edge `-0.2868` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-13.213` n `109` status `ready` deltaP `-16.0073` edge `-0.4596` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-25.1056` n `109` status `ready` deltaP `-26.072` edge `-1.6364` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
