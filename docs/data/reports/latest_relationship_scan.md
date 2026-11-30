# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T05:07:26.538305+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8944`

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

- `market_context_high->commodity_24h` score `3.1796` n `65` status `ready` deltaP `33.1597` edge `0.0439` maxDD `0.0`
- `market_context_high->equity_24h` score `1.8444` n `65` status `ready` deltaP `15.2191` edge `0.0719` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1293` n `65` status `ready` deltaP `15.8307` edge `0.0103` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.3876` n `65` status `ready` deltaP `12.6149` edge `0.0009` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2854` n `92` status `ready` deltaP `9.0666` edge `0.0002` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.3566` n `92` status `ready` deltaP `-1.3473` edge `0.0095` maxDD `-0.366`
- `market_context_high->fx_4h` score `-0.546` n `89` status `ready` deltaP `0.8495` edge `-0.0022` maxDD `-0.9172`
- `market_context_high->index_1h` score `-0.6262` n `92` status `ready` deltaP `-3.5212` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.6392` n `92` status `ready` deltaP `-2.1739` edge `-0.0092` maxDD `-0.6603`
- `market_context_high->metal_24h` score `-0.9573` n `65` status `ready` deltaP `3.3307` edge `-0.0402` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.2637` n `89` status `ready` deltaP `-3.4188` edge `-0.0089` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-1.5495` n `89` status `ready` deltaP `-15.8913` edge `0.0418` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.0379` n `89` status `ready` deltaP `-12.0855` edge `-0.0059` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.1528` n `92` status `ready` deltaP `-4.6407` edge `-0.0554` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-2.1829` n `89` status `ready` deltaP `-5.8184` edge `-0.0374` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-2.4062` n `92` status `ready` deltaP `-9.4442` edge `-0.0467` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.4288` n `89` status `ready` deltaP `-0.5961` edge `0.0415` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6322` n `92` status `ready` deltaP `-13.6488` edge `-0.122` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.5311` n `89` status `ready` deltaP `-16.3658` edge `-0.3135` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.7432` n `65` status `ready` deltaP `-31.1672` edge `-0.5035` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
