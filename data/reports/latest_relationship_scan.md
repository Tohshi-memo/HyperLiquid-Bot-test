# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T15:37:32.716151+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7411`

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

- `market_context_high->unknown_4h` score `238.6974` n `116` status `ready` deltaP `0.2576` edge `19.8964` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.8527` n `116` status `ready` deltaP `37.7455` edge `0.2451` maxDD `-3.3879`
- `market_context_high->equity_24h` score `1.4006` n `116` status `ready` deltaP `8.2316` edge `0.0815` maxDD `-0.2397`
- `market_context_high->crypto_major_4h` score `1.3009` n `116` status `ready` deltaP `13.709` edge `0.5525` maxDD `-24.836`
- `market_context_high->crypto_major_24h` score `1.2246` n `116` status `ready` deltaP `12.3025` edge `1.0923` maxDD `-63.3858`
- `market_context_high->fx_1h` score `0.5072` n `116` status `ready` deltaP `13.5247` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1698` n `116` status `ready` deltaP `13.1045` edge `0.0054` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.164` n `116` status `ready` deltaP `22.1744` edge `0.0529` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.085` n `116` status `ready` deltaP `4.4121` edge `0.0162` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.4216` n `116` status `ready` deltaP `0.4491` edge `-0.0009` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7093` n `116` status `ready` deltaP `-5.2395` edge `-0.0048` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0138` n `116` status `ready` deltaP `-7.2682` edge `-0.0188` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.0483` n `116` status `ready` deltaP `-5.0568` edge `0.0339` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.0884` n `116` status `ready` deltaP `-1.8016` edge `0.0713` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3363` n `116` status `ready` deltaP `-4.0729` edge `-0.0511` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0558` n `116` status `ready` deltaP `-13.1045` edge `-0.0014` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.1037` n `116` status `ready` deltaP `-3.874` edge `-0.0402` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.5351` n `116` status `ready` deltaP `-8.4349` edge `-0.0133` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.2576` n `116` status `ready` deltaP `-17.9195` edge `-0.0588` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9091` n `116` status `ready` deltaP `-1.4667` edge `-0.2161` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
