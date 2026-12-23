# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T06:22:45.017354+00:00`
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

- `market_context_high->metal_24h` score `-0.1344` n `109` status `ready` deltaP `8.3955` edge `0.0323` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4518` n `123` status `ready` deltaP `1.3899` edge `-0.0024` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7561` n `123` status `ready` deltaP `-4.9206` edge `-0.0086` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.9102` n `123` status `ready` deltaP `2.0326` edge `-0.0185` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.2305` n `123` status `ready` deltaP `-2.2674` edge `-0.0058` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.3032` n `123` status `ready` deltaP `3.1504` edge `0.0007` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.5788` n `123` status `ready` deltaP `-12.3476` edge `-0.0124` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9085` n `123` status `ready` deltaP `-11.5744` edge `-0.0113` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.3045` n `123` status `ready` deltaP `-4.1666` edge `-0.0218` maxDD `-3.0638`
- `market_context_high->commodity_24h` score `-2.9013` n `109` status `ready` deltaP `-4.1571` edge `-0.1142` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.3706` n `123` status `ready` deltaP `-8.9005` edge `-0.1252` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.5785` n `109` status `ready` deltaP `-14.5945` edge `-0.0488` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9177` n `123` status `ready` deltaP `-15.2439` edge `-0.139` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.0278` n `109` status `ready` deltaP `-2.7619` edge `-0.0147` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0541` n `123` status `ready` deltaP `-17.7559` edge `-0.1074` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.4826` n `123` status `ready` deltaP `-11.5744` edge `-0.1541` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.3534` n `123` status `ready` deltaP `-4.0651` edge `-0.2343` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.36` n `123` status `ready` deltaP `-1.6768` edge `-0.2603` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.6586` n `109` status `ready` deltaP `-18.6114` edge `-0.5627` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.7094` n `109` status `ready` deltaP `-26.072` edge `-1.5856` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
