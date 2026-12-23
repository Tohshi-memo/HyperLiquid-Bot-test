# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T10:07:32.365734+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10072`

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

- `market_context_high->metal_24h` score `0.0021` n `109` status `ready` deltaP `8.9163` edge `0.0402` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4398` n `123` status `ready` deltaP `1.5396` edge `-0.0024` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.6806` n `123` status `ready` deltaP `-3.8727` edge `-0.0059` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.7513` n `123` status `ready` deltaP `3.7094` edge `-0.0093` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.3623` n `123` status `ready` deltaP `-3.465` edge `-0.0088` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.3871` n `123` status `ready` deltaP `2.2357` edge `-0.0002` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.5827` n `123` status `ready` deltaP `-12.3476` edge `-0.0129` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.8882` n `123` status `ready` deltaP `-11.275` edge `-0.0116` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.43` n `109` status `ready` deltaP `-2.421` edge `-0.0865` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-2.5032` n `123` status `ready` deltaP `-5.691` edge `-0.0282` maxDD `-3.0638`
- `market_context_high->index_24h` score `-3.448` n `109` status `ready` deltaP `-14.0737` edge `-0.0414` maxDD `-1.5022`
- `market_context_high->crypto_alt_1h` score `-3.5436` n `123` status `ready` deltaP `-10.6969` edge `-0.1354` maxDD `-13.8071`
- `market_context_high->equity_4h` score `-4.0001` n `123` status `ready` deltaP `-15.8536` edge `-0.1455` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.1265` n `109` status `ready` deltaP `-3.4563` edge `-0.0183` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0817` n `123` status `ready` deltaP `-17.6062` edge `-0.1107` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.6637` n `123` status `ready` deltaP `-12.3229` edge `-0.1642` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.787` n `123` status `ready` deltaP `-6.1992` edge `-0.2562` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.8293` n `123` status `ready` deltaP `-3.6585` edge `-0.2862` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-13.291` n `109` status `ready` deltaP `-16.0073` edge `-0.4661` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-25.0978` n `109` status `ready` deltaP `-26.072` edge `-1.6354` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
