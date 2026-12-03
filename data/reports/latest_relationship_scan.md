# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T04:52:25.904840+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8622`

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

- `market_context_high->unknown_4h` score `259.4626` n `116` status `ready` deltaP `0.5625` edge `21.6248` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.8569` n `116` status `ready` deltaP `32.3635` edge `0.198` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.4348` n `116` status `ready` deltaP `12.1774` edge `0.0029` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.0392` n `116` status `ready` deltaP `10.8179` edge `0.0039` maxDD `-1.3462`
- `market_context_high->crypto_major_4h` score `0.0381` n `116` status `ready` deltaP `12.7944` edge `0.3967` maxDD `-24.836`
- `market_context_high->fx_24h` score `-0.0155` n `116` status `ready` deltaP `20.6119` edge `0.0403` maxDD `-5.0429`
- `market_context_high->equity_24h` score `-0.043` n `116` status `ready` deltaP `8.2316` edge `-0.0388` maxDD `-0.2397`
- `market_context_high->index_24h` score `-0.2623` n `116` status `ready` deltaP `3.8913` edge `0.0049` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5594` n `116` status `ready` deltaP `-1.7964` edge `-0.0036` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7007` n `116` status `ready` deltaP `-5.0898` edge `-0.0047` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9818` n `116` status `ready` deltaP `-7.1185` edge `-0.0157` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.3199` n `116` status `ready` deltaP `-3.1489` edge `0.0506` maxDD `-13.2394`
- `market_context_high->equity_1h` score `-1.3237` n `116` status `ready` deltaP `-4.3723` edge `-0.0475` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.4136` n `116` status `ready` deltaP `-10.0873` edge `0.0206` maxDD `-1.0997`
- `market_context_high->index_4h` score `-2.1118` n `116` status `ready` deltaP `-13.8667` edge `-0.0035` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2461` n `116` status `ready` deltaP `-4.4838` edge `-0.0544` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.6474` n `116` status `ready` deltaP `-9.1834` edge `-0.0227` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.9046` n `116` status `ready` deltaP `-15.0231` edge `-0.0487` maxDD `-2.1226`
- `market_context_high->crypto_major_24h` score `-4.4376` n `116` status `ready` deltaP `5.0108` edge `0.415` maxDD `-63.3858`
- `market_context_high->metal_24h` score `-5.0951` n `116` status `ready` deltaP `-1.4667` edge `-0.2316` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
