# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T04:52:36.375525+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10084`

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

- `market_context_high->metal_24h` score `-0.2609` n `109` status `ready` deltaP `7.3538` edge `0.0287` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4386` n `123` status `ready` deltaP `1.5396` edge `-0.0023` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7475` n `123` status `ready` deltaP `-4.7709` edge `-0.0085` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-1.1357` n `119` status `ready` deltaP `3.9455` edge `-0.0145` maxDD `-0.8492`
- `market_context_high->fx_4h` score `-1.1532` n `119` status `ready` deltaP `4.7742` edge `0.0011` maxDD `-0.6555`
- `market_context_high->metal_1h` score `-1.2149` n `123` status `ready` deltaP `-2.1177` edge `-0.0055` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.4536` n `119` status `ready` deltaP `-10.7194` edge `-0.0103` maxDD `-0.701`
- `market_context_high->index_1h` score `-1.8954` n `123` status `ready` deltaP `-11.4247` edge `-0.0112` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-1.977` n `119` status `ready` deltaP `-2.6363` edge `-0.0153` maxDD `-2.2167`
- `market_context_high->commodity_24h` score `-2.9685` n `109` status `ready` deltaP `-4.1571` edge `-0.1198` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.3464` n `123` status `ready` deltaP `-8.6011` edge `-0.1241` maxDD `-13.8071`
- `market_context_high->equity_4h` score `-3.5345` n `119` status `ready` deltaP `-14.3895` edge `-0.124` maxDD `-10.6567`
- `market_context_high->index_24h` score `-3.7002` n `109` status `ready` deltaP `-15.6362` edge `-0.052` maxDD `-1.5022`
- `market_context_high->fx_24h` score `-3.9693` n `109` status `ready` deltaP `-2.241` edge `-0.0133` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0817` n `123` status `ready` deltaP `-17.9056` edge `-0.1087` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.4838` n `123` status `ready` deltaP `-11.7241` edge `-0.1532` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-6.6535` n `119` status `ready` deltaP `-2.562` edge `-0.2159` maxDD `-19.7181`
- `market_context_high->crypto_major_4h` score `-6.9004` n `119` status `ready` deltaP `0.1973` edge `-0.2345` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-15.2879` n `109` status `ready` deltaP `-19.6531` edge `-0.6082` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.4995` n `109` status `ready` deltaP `-26.072` edge `-1.5587` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
