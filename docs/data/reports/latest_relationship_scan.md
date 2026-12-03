# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T02:52:28.695917+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8193`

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

- `market_context_high->unknown_4h` score `297.103` n `116` status `ready` deltaP `0.5625` edge `24.7615` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6978` n `116` status `ready` deltaP `30.9746` edge `0.194` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4099` n `116` status `ready` deltaP `11.7283` edge `0.0027` maxDD `-0.2674`
- `market_context_high->crypto_major_4h` score `0.1448` n `116` status `ready` deltaP `13.5565` edge `0.4053` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.011` n `116` status `ready` deltaP `8.2316` edge `-0.0343` maxDD `-0.2397`
- `market_context_high->fx_4h` score `-0.024` n `116` status `ready` deltaP `9.9033` edge `0.0019` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.1135` n `116` status `ready` deltaP `19.223` edge `0.037` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2635` n `116` status `ready` deltaP `3.8913` edge `0.0048` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5789` n `116` status `ready` deltaP `-2.0958` edge `-0.0041` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7077` n `116` status `ready` deltaP `-5.2395` edge `-0.0046` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0005` n `116` status `ready` deltaP `-7.4179` edge `-0.0161` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.291` n `116` status `ready` deltaP `-4.0729` edge `-0.0453` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3612` n `116` status `ready` deltaP `-3.598` edge `0.0483` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4011` n `116` status `ready` deltaP `-10.0873` edge `0.0222` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.955` n `116` status `ready` deltaP `-3.2643` edge `-0.0252` maxDD `-6.9605`
- `market_context_high->index_4h` score `-2.0211` n `116` status `ready` deltaP `-12.6472` edge `0.0` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.61` n `116` status `ready` deltaP `-8.7343` edge `-0.0209` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7183` n `116` status `ready` deltaP `-13.8036` edge `-0.0413` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.8631` n `116` status `ready` deltaP `3.6219` edge `0.3697` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.0099` n `116` status `ready` deltaP `-1.4667` edge `-0.2245` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
