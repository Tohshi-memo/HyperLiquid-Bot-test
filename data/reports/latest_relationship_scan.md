# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T10:37:31.665736+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7348`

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

- `market_context_high->unknown_4h` score `294.0533` n `116` status `ready` deltaP `1.1722` edge `24.5033` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.5219` n `116` status `ready` deltaP `36.3566` edge `0.2268` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `0.9727` n `116` status `ready` deltaP `14.0139` edge `0.5084` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.5786` n `116` status `ready` deltaP `8.2316` edge `0.013` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.4753` n `116` status `ready` deltaP `12.9259` edge `0.0031` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1357` n `116` status `ready` deltaP `12.4947` edge `0.0051` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1195` n `116` status `ready` deltaP `22.1744` edge `0.0472` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2095` n `116` status `ready` deltaP `3.8913` edge `0.0093` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5034` n `116` status `ready` deltaP `-0.7485` edge `-0.0034` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6836` n `116` status `ready` deltaP `-4.7904` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->crypto_major_1h` score `-1.0041` n `116` status `ready` deltaP `-2.101` edge `0.0841` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0169` n `116` status `ready` deltaP `-7.4179` edge `-0.0182` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.2454` n `116` status `ready` deltaP `-7.6483` edge `0.0259` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.2793` n `116` status `ready` deltaP `-3.7735` edge `-0.0458` maxDD `-3.7783`
- `market_context_high->crypto_major_24h` score `-1.7082` n `116` status `ready` deltaP `9.0039` edge `0.7383` maxDD `-63.3858`
- `market_context_high->index_4h` score `-2.0652` n `116` status `ready` deltaP `-13.1045` edge `-0.0026` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2027` n `116` status `ready` deltaP `-3.874` edge `-0.0529` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.3449` n `116` status `ready` deltaP `-7.9858` edge `0.0081` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0368` n `116` status `ready` deltaP `-16.0902` edge `-0.0526` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9931` n `116` status `ready` deltaP `-1.4667` edge `-0.2231` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
