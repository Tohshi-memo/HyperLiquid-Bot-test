# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T04:22:23.517874+00:00`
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

- `market_context_high->commodity_24h` score `3.3112` n `65` status `ready` deltaP `33.6806` edge `0.0514` maxDD `0.0`
- `market_context_high->equity_24h` score `1.6788` n `65` status `ready` deltaP `15.2191` edge `0.0581` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1413` n `65` status `ready` deltaP `15.8307` edge `0.0113` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.3636` n `65` status `ready` deltaP `12.6149` edge `-0.0011` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2776` n `92` status `ready` deltaP `8.9169` edge `0.0002` maxDD `-0.2578`
- `market_context_high->fx_4h` score `-0.3457` n `86` status `ready` deltaP `2.1909` edge `0.0011` maxDD `-0.561`
- `market_context_high->commodity_1h` score `-0.3481` n `92` status `ready` deltaP `-1.1976` edge `0.0096` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.6254` n `92` status `ready` deltaP `-3.5212` edge `-0.0055` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.6423` n `92` status `ready` deltaP `-2.1739` edge `-0.0096` maxDD `-0.6603`
- `market_context_high->metal_24h` score `-0.933` n `65` status `ready` deltaP `3.6779` edge `-0.0394` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.3519` n `86` status `ready` deltaP `-4.2506` edge `-0.0107` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-1.7182` n `86` status `ready` deltaP `-17.7857` edge `0.0328` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-2.1564` n `92` status `ready` deltaP `-4.6407` edge `-0.0557` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1603` n `86` status `ready` deltaP `-14.1236` edge `-0.008` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.3873` n `86` status `ready` deltaP `-7.7389` edge `-0.0508` maxDD `-6.9605`
- `market_context_high->crypto_major_1h` score `-2.4265` n `92` status `ready` deltaP `-9.5939` edge `-0.0483` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.7206` n `86` status `ready` deltaP `-2.4425` edge `0.0164` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.6586` n `92` status `ready` deltaP `-13.7985` edge `-0.1232` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.881` n `86` status `ready` deltaP `-18.8351` edge `-0.3419` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.6112` n `65` status `ready` deltaP `-31.1672` edge `-0.4925` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
