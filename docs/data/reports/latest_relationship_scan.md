# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T09:52:34.043043+00:00`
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

- `market_context_high->metal_24h` score `-0.0051` n `109` status `ready` deltaP `8.9163` edge `0.0396` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.453` n `123` status `ready` deltaP `1.3899` edge `-0.0025` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.6899` n `123` status `ready` deltaP `-4.0224` edge `-0.0061` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.7701` n `123` status `ready` deltaP `3.5569` edge `-0.0107` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.3623` n `123` status `ready` deltaP `-3.465` edge `-0.0088` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.3725` n `123` status `ready` deltaP `2.3882` edge `0.0` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.5827` n `123` status `ready` deltaP `-12.3476` edge `-0.0129` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9002` n `123` status `ready` deltaP `-11.4247` edge `-0.0116` maxDD `-0.9799`
- `market_context_high->commodity_24h` score `-2.4751` n `109` status `ready` deltaP `-2.5946` edge `-0.0891` maxDD `-2.3222`
- `market_context_high->metal_4h` score `-2.4851` n `123` status `ready` deltaP `-5.5386` edge `-0.0277` maxDD `-3.0638`
- `market_context_high->index_24h` score `-3.454` n `109` status `ready` deltaP `-14.0737` edge `-0.0419` maxDD `-1.5022`
- `market_context_high->crypto_alt_1h` score `-3.5319` n `123` status `ready` deltaP `-10.5472` edge `-0.1349` maxDD `-13.8071`
- `market_context_high->equity_4h` score `-3.9993` n `123` status `ready` deltaP `-15.8536` edge `-0.1454` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.1241` n `109` status `ready` deltaP `-3.4563` edge `-0.0181` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0673` n `123` status `ready` deltaP `-17.4565` edge `-0.1105` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.6577` n `123` status `ready` deltaP `-12.3229` edge `-0.1637` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.758` n `123` status `ready` deltaP `-6.0468` edge `-0.2548` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.8015` n `123` status `ready` deltaP `-3.5061` edge `-0.2849` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-13.3853` n `109` status `ready` deltaP `-16.1809` edge `-0.4728` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-25.0861` n `109` status `ready` deltaP `-26.072` edge `-1.6339` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
