# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T04:37:23.865060+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8951`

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

- `market_context_high->commodity_24h` score `3.2674` n `65` status `ready` deltaP `33.5069` edge `0.0489` maxDD `0.0`
- `market_context_high->equity_24h` score `1.734` n `65` status `ready` deltaP `15.2191` edge `0.0627` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1377` n `65` status `ready` deltaP `15.8307` edge `0.011` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.372` n `65` status `ready` deltaP `12.6149` edge `-0.0004` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2776` n `92` status `ready` deltaP `8.9169` edge `0.0002` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.3559` n `92` status `ready` deltaP `-1.3473` edge `0.0096` maxDD `-0.366`
- `market_context_high->fx_4h` score `-0.4263` n `87` status `ready` deltaP `1.6296` edge `-0.0002` maxDD `-0.6948`
- `market_context_high->index_1h` score `-0.6262` n `92` status `ready` deltaP `-3.5212` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.6415` n `92` status `ready` deltaP `-2.1739` edge `-0.0095` maxDD `-0.6603`
- `market_context_high->metal_24h` score `-0.9354` n `65` status `ready` deltaP `3.6779` edge `-0.0397` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.2919` n `87` status `ready` deltaP `-3.6358` edge `-0.0098` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-1.6657` n `87` status `ready` deltaP `-17.1362` edge `0.0352` maxDD `-1.0946`
- `market_context_high->index_4h` score `-2.1171` n `87` status `ready` deltaP `-13.4286` edge `-0.0071` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.1612` n `92` status `ready` deltaP `-4.6407` edge `-0.0561` maxDD `-3.7783`
- `market_context_high->equity_4h` score `-2.3065` n `87` status `ready` deltaP `-7.084` edge `-0.0448` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-2.4265` n `92` status `ready` deltaP `-9.5939` edge `-0.0483` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.6408` n `87` status `ready` deltaP `-1.9134` edge `0.0231` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6586` n `92` status `ready` deltaP `-13.7985` edge `-0.1232` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.7616` n `87` status `ready` deltaP `-17.9931` edge `-0.3322` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.6568` n `65` status `ready` deltaP `-31.1672` edge `-0.4963` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
