# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T01:09:32.338155+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7375`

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

- `market_context_high->unknown_4h` score `216.0809` n `116` status `ready` deltaP `0.2576` edge `18.0117` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7423` n `116` status `ready` deltaP `37.7455` edge `0.2359` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.2002` n `116` status `ready` deltaP `16.8164` edge `1.4437` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9536` n `116` status `ready` deltaP `8.7524` edge `0.1241` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `0.9942` n `116` status `ready` deltaP `13.5565` edge `0.5142` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.5321` n `116` status `ready` deltaP `13.9738` edge `0.0034` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1741` n `116` status `ready` deltaP `22.1744` edge `0.0542` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1404` n `116` status `ready` deltaP `12.4947` edge `0.0057` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0406` n `116` status `ready` deltaP `4.4121` edge `0.0199` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.3842` n `116` status `ready` deltaP `1.1976` edge `-0.0011` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.721` n `116` status `ready` deltaP `-5.3892` edge `-0.0053` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.9512` n `116` status `ready` deltaP `-3.6849` edge `0.0372` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9951` n `116` status `ready` deltaP `-7.1185` edge `-0.0174` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.023` n `116` status `ready` deltaP `-0.3046` edge `0.0697` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3993` n `116` status `ready` deltaP `-4.6355` edge `-0.0557` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.0636` n `116` status `ready` deltaP `-13.1045` edge `-0.0024` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.183` n `116` status `ready` deltaP `-3.7216` edge `-0.0519` maxDD `-6.9193`
- `market_context_high->crypto_alt_1h` score `-2.3785` n `116` status `ready` deltaP `-6.7882` edge `-0.0042` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.848` n `116` status `ready` deltaP `-15.7853` edge `-0.0389` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.6187` n `116` status `ready` deltaP `-1.4667` edge `-0.1919` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
