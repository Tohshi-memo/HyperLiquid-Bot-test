# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T15:37:33.669283+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8220`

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

- `market_context_high->unknown_4h` score `275.7348` n `116` status `ready` deltaP `0.7149` edge `22.9798` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.5766` n `116` status `ready` deltaP `29.7594` edge `0.192` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3149` n `116` status `ready` deltaP `10.0816` edge `0.0015` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.1029` n `116` status `ready` deltaP `8.8362` edge `-0.0011` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2722` n `116` status `ready` deltaP `16.966` edge `0.0317` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6599` n `116` status `ready` deltaP `-3.2934` edge `-0.0065` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.7459` n `116` status `ready` deltaP `-5.5389` edge `-0.0075` maxDD `-0.4295`
- `market_context_high->index_24h` score `-0.7919` n `116` status `ready` deltaP `-0.449` edge `-0.0103` maxDD `-0.2158`
- `market_context_high->crypto_major_4h` score `-0.9285` n `116` status `ready` deltaP `8.8309` edge `0.2992` maxDD `-24.836`
- `market_context_high->metal_1h` score `-1.105` n `116` status `ready` deltaP `-8.3161` edge `-0.0235` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.5757` n `116` status `ready` deltaP `-4.522` edge `-0.0788` maxDD `-3.7783`
- `market_context_high->commodity_4h` score `-1.592` n `116` status `ready` deltaP `-12.6788` edge `0.015` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6614` n `116` status `ready` deltaP `-4.6459` edge `0.0168` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1769` n `116` status `ready` deltaP `-14.324` edge `-0.0088` maxDD `-0.984`
- `market_context_high->equity_24h` score `-2.2948` n `116` status `ready` deltaP `3.5441` edge `-0.1952` maxDD `-0.2397`
- `market_context_high->equity_4h` score `-2.749` n `116` status `ready` deltaP `-5.0935` edge `-0.1148` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.9273` n `116` status `ready` deltaP `-9.7822` edge `-0.0546` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.1166` n `116` status `ready` deltaP `-15.6329` edge `-0.0623` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.5184` n `116` status `ready` deltaP `-0.0778` edge `-0.1928` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.8757` n `116` status `ready` deltaP `-4.017` edge `0.1626` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
