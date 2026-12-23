# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T14:37:38.601843+00:00`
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

- `market_context_high->fx_1h` score `-0.2906` n `117` status `ready` deltaP `2.8226` edge `-0.0011` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.3839` n `102` status `ready` deltaP `5.4534` edge `0.0139` maxDD `-2.9576`
- `market_context_high->fx_4h` score `-0.7837` n `116` status `ready` deltaP `4.1579` edge `0.0021` maxDD `-0.7573`
- `market_context_high->commodity_4h` score `-0.8277` n `116` status `ready` deltaP `3.3957` edge `-0.017` maxDD `-1.2732`
- `market_context_high->commodity_1h` score `-0.8655` n `117` status `ready` deltaP `-5.6183` edge `-0.0143` maxDD `-1.4027`
- `market_context_high->metal_1h` score `-1.3182` n `117` status `ready` deltaP `-3.0785` edge `-0.0077` maxDD `-1.1966`
- `market_context_high->commodity_24h` score `-1.6372` n `102` status `ready` deltaP `-1.9404` edge `-0.0971` maxDD `-2.3222`
- `market_context_high->index_4h` score `-1.6682` n `116` status `ready` deltaP `-13.8562` edge `-0.0138` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9809` n `117` status `ready` deltaP `-11.7944` edge `-0.0116` maxDD `-0.9877`
- `market_context_high->fx_24h` score `-2.4539` n `102` status `ready` deltaP `-1.0008` edge `-0.0135` maxDD `-4.8882`
- `market_context_high->metal_4h` score `-2.5183` n `116` status `ready` deltaP `-6.9018` edge `-0.0299` maxDD `-2.3824`
- `market_context_high->index_24h` score `-2.5632` n `102` status `ready` deltaP `-17.8513` edge `-0.0575` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-4.2343` n `116` status `ready` deltaP `-17.809` edge `-0.1625` maxDD `-12.931`
- `market_context_high->crypto_major_4h` score `-4.3854` n `116` status `ready` deltaP `-1.4824` edge `-0.245` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.2025` n `117` status `ready` deltaP `-17.9513` edge `-0.1153` maxDD `-10.5518`
- `market_context_high->crypto_alt_1h` score `-5.7531` n `117` status `ready` deltaP `-11.7317` edge `-0.1421` maxDD `-14.3959`
- `market_context_high->crypto_major_1h` score `-6.9433` n `117` status `ready` deltaP `-13.5908` edge `-0.1753` maxDD `-15.6828`
- `market_context_high->crypto_alt_4h` score `-7.6642` n `116` status `ready` deltaP `-5.8347` edge `-0.2484` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.91` n `102` status `ready` deltaP `-18.127` edge `-0.6149` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-41.7545` n `102` status `ready` deltaP `-31.4236` edge `-1.8616` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
