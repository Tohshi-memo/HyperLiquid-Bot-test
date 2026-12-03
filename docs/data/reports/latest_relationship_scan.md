# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T12:07:35.082451+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7406`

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

- `market_context_high->unknown_4h` score `277.8929` n `116` status `ready` deltaP `1.1722` edge `23.1566` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.6989` n `116` status `ready` deltaP `37.3983` edge `0.2346` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `1.2085` n `116` status `ready` deltaP `14.3187` edge `0.5366` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.8786` n `116` status `ready` deltaP `8.2316` edge `0.038` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.4589` n `116` status `ready` deltaP `12.6265` edge `0.003` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.1611` n `116` status `ready` deltaP `12.9521` edge `0.0053` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1344` n `116` status `ready` deltaP `22.1744` edge `0.0491` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.1783` n `116` status `ready` deltaP `3.8913` edge `0.0119` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.473` n `116` status `ready` deltaP `-0.2994` edge `-0.0025` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6306` n `116` status `ready` deltaP `-3.8922` edge `-0.0037` maxDD `-0.4295`
- `market_context_high->crypto_major_24h` score `-0.7313` n `116` status `ready` deltaP `10.0455` edge `0.8566` maxDD `-63.3858`
- `market_context_high->crypto_major_1h` score `-0.9223` n `116` status `ready` deltaP `-1.6519` edge `0.0916` maxDD `-13.2394`
- `market_context_high->metal_1h` score `-1.0013` n `116` status `ready` deltaP `-7.1185` edge `-0.0182` maxDD `-1.0176`
- `market_context_high->commodity_4h` score `-1.1744` n `116` status `ready` deltaP `-6.7336` edge `0.0289` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.1975` n `116` status `ready` deltaP `-3.025` edge `-0.0403` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.0305` n `116` status `ready` deltaP `-12.6472` edge `-0.0012` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0885` n `116` status `ready` deltaP `-3.4167` edge `-0.0413` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.3129` n `116` status `ready` deltaP `-7.6864` edge `0.0102` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0586` n `116` status `ready` deltaP `-16.2427` edge `-0.0534` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9583` n `116` status `ready` deltaP `-1.4667` edge `-0.2202` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
