# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T06:07:38.924593+00:00`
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

- `market_context_high->metal_24h` score `-0.1555` n `109` status `ready` deltaP `8.2219` edge `0.0317` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4518` n `123` status `ready` deltaP `1.3899` edge `-0.0024` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7475` n `123` status `ready` deltaP `-4.7709` edge `-0.0085` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.9095` n `123` status `ready` deltaP `2.0326` edge `-0.0184` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.2281` n `123` status `ready` deltaP `-2.2674` edge `-0.0056` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.3178` n `123` status `ready` deltaP `2.9979` edge `0.0005` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.5701` n `123` status `ready` deltaP `-12.1952` edge `-0.0123` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9085` n `123` status `ready` deltaP `-11.5744` edge `-0.0113` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.3021` n `123` status `ready` deltaP `-4.1666` edge `-0.0216` maxDD `-3.0638`
- `market_context_high->commodity_24h` score `-2.9133` n `109` status `ready` deltaP `-4.1571` edge `-0.1152` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.3542` n `123` status `ready` deltaP `-8.7508` edge `-0.1241` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.5996` n `109` status `ready` deltaP `-14.7681` edge `-0.0494` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9058` n `123` status `ready` deltaP `-15.0915` edge `-0.1385` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.0254` n `109` status `ready` deltaP `-2.7619` edge `-0.0145` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0505` n `123` status `ready` deltaP `-17.7559` edge `-0.1071` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.4515` n `123` status `ready` deltaP `-11.4247` edge `-0.1525` maxDD `-15.7166`
- `market_context_high->crypto_major_4h` score `-7.3118` n `123` status `ready` deltaP `-1.5244` edge `-0.2573` maxDD `-20.6814`
- `market_context_high->crypto_alt_4h` score `-7.3318` n `123` status `ready` deltaP `-4.0651` edge `-0.2325` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-14.7552` n `109` status `ready` deltaP `-18.785` edge `-0.5696` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.6665` n `109` status `ready` deltaP `-26.072` edge `-1.5801` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
