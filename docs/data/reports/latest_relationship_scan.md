# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T10:22:26.392911+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7418`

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

- `market_context_high->unknown_4h` score `298.3961` n `116` status `ready` deltaP `1.1722` edge `24.8652` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `4.4889` n `116` status `ready` deltaP `36.183` edge `0.2252` maxDD `-3.3879`
- `market_context_high->crypto_major_4h` score `0.9149` n `116` status `ready` deltaP `13.8614` edge `0.502` maxDD `-24.836`
- `market_context_high->equity_24h` score `0.5402` n `116` status `ready` deltaP `8.2316` edge `0.0098` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.4838` n `116` status `ready` deltaP `13.0756` edge `0.0032` maxDD `-0.2674`
- `market_context_high->fx_4h` score `0.127` n `116` status `ready` deltaP `12.3423` edge `0.005` maxDD `-1.3462`
- `market_context_high->fx_24h` score `0.1172` n `116` status `ready` deltaP `22.1744` edge `0.0469` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2119` n `116` status `ready` deltaP `3.8913` edge `0.0091` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5135` n `116` status `ready` deltaP `-0.8982` edge `-0.0037` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6836` n `116` status `ready` deltaP `-4.7904` edge `-0.0045` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0138` n `116` status `ready` deltaP `-7.4179` edge `-0.0178` maxDD `-1.0176`
- `market_context_high->crypto_major_1h` score `-1.015` n `116` status `ready` deltaP `-2.101` edge `0.0827` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.2588` n `116` status `ready` deltaP `-7.8007` edge `0.0252` maxDD `-1.0997`
- `market_context_high->equity_1h` score `-1.2903` n `116` status `ready` deltaP `-3.9232` edge `-0.0462` maxDD `-3.7783`
- `market_context_high->crypto_major_24h` score `-1.8553` n `116` status `ready` deltaP `8.8302` edge `0.7206` maxDD `-63.3858`
- `market_context_high->index_4h` score `-2.0746` n `116` status `ready` deltaP `-13.2569` edge `-0.0028` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.2247` n `116` status `ready` deltaP `-4.0265` edge `-0.0547` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.3643` n `116` status `ready` deltaP `-8.1355` edge `0.0066` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0222` n `116` status `ready` deltaP `-15.9378` edge `-0.0524` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.9979` n `116` status `ready` deltaP `-1.4667` edge `-0.2235` maxDD `-7.6573`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
