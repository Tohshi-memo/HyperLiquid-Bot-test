# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-02T16:52:38.427729+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8124`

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

- `market_context_high->unknown_4h` score `282.0242` n `116` status `ready` deltaP `0.8674` edge `23.5029` maxDD `-0.2002`
- `market_context_high->commodity_24h` score `3.6645` n `116` status `ready` deltaP `30.4538` edge `0.1947` maxDD `-3.3879`
- `market_context_high->fx_1h` score `0.3577` n `116` status `ready` deltaP `10.8301` edge `0.002` maxDD `-0.2674`
- `market_context_high->fx_4h` score `-0.0515` n `116` status `ready` deltaP `9.5984` edge `0.0004` maxDD `-1.3462`
- `market_context_high->fx_24h` score `-0.2412` n `116` status `ready` deltaP `17.4869` edge `0.0322` maxDD `-5.0429`
- `market_context_high->commodity_1h` score `-0.6233` n `116` status `ready` deltaP `-2.8443` edge `-0.0048` maxDD `-1.1581`
- `market_context_high->crypto_major_4h` score `-0.6565` n `116` status `ready` deltaP `9.5931` edge `0.329` maxDD `-24.836`
- `market_context_high->index_24h` score `-0.6576` n `116` status `ready` deltaP `0.4191` edge `-0.0049` maxDD `-0.2158`
- `market_context_high->index_1h` score `-0.7225` n `116` status `ready` deltaP `-5.2395` edge `-0.0065` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-1.0613` n `116` status `ready` deltaP `-7.867` edge `-0.0209` maxDD `-1.0176`
- `market_context_high->equity_1h` score `-1.4969` n `116` status `ready` deltaP `-4.3723` edge `-0.0697` maxDD `-3.7783`
- `market_context_high->equity_24h` score `-1.503` n `116` status `ready` deltaP `4.4121` edge `-0.135` maxDD `-0.2397`
- `market_context_high->commodity_4h` score `-1.5487` n `116` status `ready` deltaP `-12.2214` edge `0.0175` maxDD `-1.0997`
- `market_context_high->crypto_major_1h` score `-1.6271` n `116` status `ready` deltaP `-4.7956` edge `0.0222` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.1322` n `116` status `ready` deltaP `-14.0191` edge `-0.0051` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.4955` n `116` status `ready` deltaP `-5.0935` edge `-0.0823` maxDD `-6.9605`
- `market_context_high->crypto_alt_1h` score `-2.847` n `116` status `ready` deltaP `-9.6325` edge `-0.0453` maxDD `-16.7721`
- `market_context_high->metal_4h` score `-3.0446` n `116` status `ready` deltaP `-15.6329` edge `-0.0563` maxDD `-2.1226`
- `market_context_high->metal_24h` score `-4.4452` n `116` status `ready` deltaP `-0.0778` edge `-0.1867` maxDD `-7.6573`
- `market_context_high->crypto_major_24h` score `-6.5006` n `116` status `ready` deltaP `-3.1489` edge `0.2049` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
