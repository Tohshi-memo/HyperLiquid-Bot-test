# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-04T22:52:34.267953+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `6100`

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

- `market_context_high->unknown_4h` score `293.9477` n `116` status `ready` deltaP `2.0869` edge `24.4884` maxDD `-0.2004`
- `market_context_high->equity_24h` score `6.057` n `116` status `ready` deltaP `13.4399` edge `0.4348` maxDD `-0.2384`
- `market_context_high->crypto_major_24h` score `5.7739` n `116` status `ready` deltaP `15.7747` edge `1.6524` maxDD `-63.3858`
- `market_context_high->commodity_24h` score `5.2855` n `116` status `ready` deltaP `39.4816` edge `0.2696` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `2.4791` n `116` status `ready` deltaP `17.9773` edge `0.6751` maxDD `-24.836`
- `market_context_high->index_24h` score `1.2945` n `116` status `ready` deltaP `13.9608` edge `0.0675` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.4207` n `116` status `ready` deltaP `12.0277` edge `0.0021` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.18` n `116` status `ready` deltaP `7.0069` edge `0.0012` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.1968` n `116` status `ready` deltaP `16.2716` edge `0.046` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.2682` n `116` status `ready` deltaP `3.1437` edge `0.0008` maxDD `-1.1581`
- `market_context_high->crypto_major_1h` score `-0.4212` n `116` status `ready` deltaP `2.8391` edge `0.1259` maxDD `-13.2394`
- `market_context_high->index_1h` score `-0.5917` n `116` status `ready` deltaP `-3.5928` edge `-0.0007` maxDD `-0.4295`
- `market_context_high->commodity_4h` score `-0.8104` n `116` status `ready` deltaP `-1.3983` edge `0.04` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-0.9323` n `116` status `ready` deltaP `-2.39` edge `-0.0108` maxDD `-3.7569`
- `market_context_high->equity_4h` score `-0.9406` n `116` status `ready` deltaP `-0.2155` edge `0.084` maxDD `-6.9193`
- `market_context_high->metal_1h` score `-0.9538` n `116` status `ready` deltaP `-6.8191` edge `-0.0141` maxDD `-1.0176`
- `market_context_high->crypto_alt_1h` score `-1.776` n `116` status `ready` deltaP `-2.7463` edge `0.0461` maxDD `-16.7721`
- `market_context_high->index_4h` score `-1.7865` n `116` status `ready` deltaP `-10.0557` edge `0.0128` maxDD `-0.984`
- `market_context_high->metal_4h` score `-2.8236` n `116` status `ready` deltaP `-15.4805` edge `-0.0389` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-3.6324` n `116` status `ready` deltaP `3.0472` edge `-0.1398` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
