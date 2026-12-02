# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T13:07:29.473414+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8200`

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

- `market_context_high->unknown_4h` score `257.7456` n `116` status `ready` deltaP `0.7149` edge `21.4807` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.5874` n `116` status `ready` deltaP `29.7594` edge `0.1929` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.2565` n `116` status `ready` deltaP `9.0337` edge `0.001` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1977` n `116` status `ready` deltaP `7.3118` edge `-0.0031` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2777` n `116` status `ready` deltaP `16.966` edge `0.031` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.7043` n `116` status `ready` deltaP `-3.8922` edge `-0.0082` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.707` n `116` status `ready` deltaP `-4.9401` edge `-0.0065` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.8831` n `116` status `ready` deltaP `-0.449` edge `-0.0179` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-1.0161` n `116` status `ready` deltaP `-7.4179` edge `-0.0181` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-1.3201` n `116` status `ready` deltaP `7.9163` edge `0.2551` maxDD `-24.836`
- `market_context_high->equity_1h` score `-1.4197` n `116` status `ready` deltaP `-3.7735` edge `-0.0638` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.7086` n `116` status `ready` deltaP `-14.0507` edge `0.0092` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.7245` n `116` status `ready` deltaP `-5.2447` edge `0.0127` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1916` n `116` status `ready` deltaP `-14.1716` edge `-0.0117` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.8985` n `116` status `ready` deltaP `-4.7887` edge `-0.136` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9234` n `116` status `ready` deltaP `-9.7822` edge `-0.0541` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0862` n `116` status `ready` deltaP `-15.328` edge `-0.0618` maxDD `-2.1226`
- `market_context_high->equity_24h` score `-3.381` n `116` status `ready` deltaP `3.1969` edge `-0.2834` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-4.6396` n `116` status `ready` deltaP `-0.0778` edge `-0.2029` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.224` n `116` status `ready` deltaP `-7.3591` edge `-0.0805` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
