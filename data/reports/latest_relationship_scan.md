# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T08:07:37.961223+00:00`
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

- `market_context_high->metal_24h` score `-0.0459` n `109` status `ready` deltaP `8.9163` edge `0.0362` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4781` n `123` status `ready` deltaP `1.0905` edge `-0.0026` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.6938` n `123` status `ready` deltaP `-4.0224` edge `-0.0066` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8662` n `123` status `ready` deltaP `2.4899` edge `-0.0159` maxDD `-1.2732`
- `market_context_high->metal_1h` score `-1.2533` n `123` status `ready` deltaP `-2.4171` edge `-0.0067` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.2764` n `123` status `ready` deltaP `3.4553` edge `0.0009` maxDD `-0.7573`
- `market_context_high->index_4h` score `-1.5812` n `123` status `ready` deltaP `-12.3476` edge `-0.0127` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9265` n `123` status `ready` deltaP `-11.7241` edge `-0.0118` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.3663` n `123` status `ready` deltaP `-4.6239` edge `-0.0239` maxDD `-3.0638`
- `market_context_high->commodity_24h` score `-2.7475` n `109` status `ready` deltaP `-3.8099` edge `-0.1037` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.4438` n `123` status `ready` deltaP `-9.649` edge `-0.1296` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.4936` n `109` status `ready` deltaP `-14.0737` edge `-0.0452` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.9719` n `123` status `ready` deltaP `-15.7012` edge `-0.1429` maxDD `-12.931`
- `market_context_high->fx_24h` score `-4.1085` n `109` status `ready` deltaP `-3.4563` edge `-0.0168` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.1153` n `123` status `ready` deltaP `-17.9056` edge `-0.1115` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.6073` n `123` status `ready` deltaP `-12.3229` edge `-0.1595` maxDD `-15.7166`
- `market_context_high->crypto_alt_4h` score `-7.5358` n `123` status `ready` deltaP `-4.9797` edge `-0.2434` maxDD `-22.1109`
- `market_context_high->crypto_major_4h` score `-7.5805` n `123` status `ready` deltaP `-2.439` edge `-0.2736` maxDD `-20.6814`
- `market_context_high->equity_24h` score `-14.0057` n `109` status `ready` deltaP `-17.3962` edge `-0.5164` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.9644` n `109` status `ready` deltaP `-26.072` edge `-1.6183` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
