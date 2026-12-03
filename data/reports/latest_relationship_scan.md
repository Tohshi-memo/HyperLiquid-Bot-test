# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-03T00:37:31.951281+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8114`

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

- `market_context_high->unknown_4h` score `306.36` n `116` status `ready` deltaP `0.7149` edge `25.5319` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6249` n `116` status `ready` deltaP `30.4538` edge `0.1914` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3826` n `116` status `ready` deltaP `11.2792` edge `0.0022` maxDD `-0.2674`
- `market_context_high->equity_24h` score `0.0482` n `116` status `ready` deltaP `8.2316` edge `-0.0312` maxDD `-0.2397`
- `market_context_high->crypto_major_4h` score `0.002` n `116` status `ready` deltaP `12.6419` edge `0.3931` maxDD `-24.836`
- `market_context_high->fx_4h` score `-0.0484` n `116` status `ready` deltaP `9.5984` edge `0.0008` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.1758` n `116` status `ready` deltaP `18.3549` edge `0.0348` maxDD `-5.0429`
- `market_context_high->index_24h` score `-0.2858` n `116` status `ready` deltaP `3.7177` edge `0.0041` maxDD `-0.2158`
- `market_context_high->commodity_1h` score `-0.5983` n `116` status `ready` deltaP `-2.3952` edge `-0.0046` maxDD `-1.1581`
- `market_context_high->index_1h` score `-0.6439` n `116` status `ready` deltaP `-4.1916` edge `-0.0034` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.9592` n `116` status `ready` deltaP `-6.8191` edge `-0.0148` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.178` n `116` status `ready` deltaP `-3.1747` edge `-0.0368` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-1.3565` n `116` status `ready` deltaP `-3.4483` edge `0.0479` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-1.4517` n `116` status `ready` deltaP `-10.8495` edge `0.0208` maxDD `-1.0997`
- `market_context_high->equity_4h` score `-1.8829` n `116` status `ready` deltaP `-2.9594` edge `-0.018` maxDD `-6.9605`
- `market_context_high->index_4h` score `-1.988` n `116` status `ready` deltaP `-12.1899` edge `0.0012` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-2.5804` n `116` status `ready` deltaP `-8.4349` edge `-0.0191` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-2.7631` n `116` status `ready` deltaP `-14.1085` edge `-0.043` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.8472` n `116` status `ready` deltaP `-1.2931` edge `-0.2121` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-5.1721` n `116` status `ready` deltaP `2.0594` edge `0.3405` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
