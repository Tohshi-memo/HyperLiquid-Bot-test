# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T00:22:42.954721+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7322`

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

- `market_context_high->unknown_4h` score `221.4953` n `116` status `ready` deltaP `0.2576` edge `18.4629` maxDD `-0.2004`
- `market_context_high->commodity_24h` score `4.7579` n `116` status `ready` deltaP `37.7455` edge `0.2372` maxDD `-3.3879`
- `market_context_high->crypto_major_24h` score `4.0288` n `116` status `ready` deltaP `16.2955` edge `1.4252` maxDD `-63.3858`
- `market_context_high->equity_24h` score `1.9728` n `116` status `ready` deltaP `8.7524` edge `0.1257` maxDD `-0.2384`
- `market_context_high->crypto_major_4h` score `0.9825` n `116` status `ready` deltaP `13.5565` edge `0.5127` maxDD `-24.836`
- `market_context_high->fx_1h` score `0.515` n `116` status `ready` deltaP `13.6744` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_24h` score `0.1734` n `116` status `ready` deltaP `22.1744` edge `0.0541` maxDD `-5.0429`
- `market_context_high->fx_4h` score `0.1389` n `116` status `ready` deltaP `12.4947` edge `0.0055` maxDD `-1.3462`
- `market_context_high->index_24h` score `-0.0418` n `116` status `ready` deltaP `4.4121` edge `0.0198` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4013` n `116` status `ready` deltaP `0.8982` edge `-0.0013` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7225` n `116` status `ready` deltaP `-5.3892` edge `-0.0055` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.9646` n `116` status `ready` deltaP `-3.8373` edge `0.0365` maxDD `-1.0997`
- `market_context_high->metal_1h` score `-0.9982` n `116` status `ready` deltaP `-7.1185` edge `-0.0178` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.0074` n `116` status `ready` deltaP `-0.3046` edge `0.0717` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.4118` n `116` status `ready` deltaP `-4.6355` edge `-0.0573` maxDD `-3.7569`
- `market_context_high->index_4h` score `-2.0714` n `116` status `ready` deltaP `-13.1045` edge `-0.0034` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.254` n `116` status `ready` deltaP `-3.7216` edge `-0.061` maxDD `-6.9193`
- `market_context_high->crypto_alt_1h` score `-2.3887` n `116` status `ready` deltaP `-6.9379` edge `-0.0045` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.924` n `116` status `ready` deltaP `-16.0902` edge `-0.0432` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.6451` n `116` status `ready` deltaP `-1.4667` edge `-0.1941` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
