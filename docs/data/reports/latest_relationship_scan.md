# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-01T22:07:27.582262+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `7704`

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

- `market_context_high->unknown_4h` score `164.8808` n `116` status `ready` deltaP `0.41` edge `13.744` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.7985` n `111` status `ready` deltaP `29.2934` edge `0.2136` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3382` n `116` status `ready` deltaP `10.5307` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1782` n `116` status `ready` deltaP `7.3118` edge `-0.0006` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.3462` n `111` status `ready` deltaP `16.4133` edge `0.0259` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6054` n `116` status `ready` deltaP `-2.2455` edge `-0.0065` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6423` n `116` status `ready` deltaP `-4.0419` edge `-0.0042` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.8884` n `116` status `ready` deltaP `-5.7712` edge `-0.0127` maxDD `-1.0176`
- `market_context_high->crypto_major_4h` score `-0.9614` n `116` status `ready` deltaP `9.5931` edge `0.2899` maxDD `-24.836`
- `market_context_high->index_24h` score `-1.1849` n `111` status `ready` deltaP `-1.9566` edge `-0.033` maxDD `-0.2158`
- `market_context_high->equity_1h` score `-1.2108` n `116` status `ready` deltaP `-2.5759` edge `-0.045` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.5024` n `116` status `ready` deltaP `-10.8495` edge `0.0143` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.5982` n `116` status `ready` deltaP `-4.6459` edge `0.0249` maxDD `-13.2394`
- `market_context_high->index_4h` score `-1.9859` n `116` status `ready` deltaP `-11.5801` edge `-0.0026` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3049` n `116` status `ready` deltaP `-3.874` edge `-0.066` maxDD `-6.9605`
- `market_context_high->metal_4h` score `-2.4352` n `116` status `ready` deltaP `-11.0597` edge `-0.036` maxDD `-2.1226`
- `market_context_high->crypto_alt_1h` score `-2.8315` n `116` status `ready` deltaP `-9.0337` edge `-0.0473` maxDD `-16.7721`
- `market_context_high->equity_24h` score `-6.1398` n `111` status `ready` deltaP `0.6475` edge `-0.4963` maxDD `-0.2397`
- `market_context_high->metal_24h` score `-6.1759` n `111` status `ready` deltaP `-9.0512` edge `-0.2711` maxDD `-7.6573`
- `market_context_high->crypto_alt_4h` score `-7.0178` n `116` status `ready` deltaP `-5.2249` edge `-0.0683` maxDD `-52.3937`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
