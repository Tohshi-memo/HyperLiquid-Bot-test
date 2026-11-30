# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T19:52:31.302343+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8516`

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

- `market_context_high->unknown_4h` score `12.3715` n `92` status `ready` deltaP `1.7895` edge `1.0257` maxDD `-0.2001`
- `market_context_high->equity_24h` score `3.507` n `80` status `ready` deltaP `14.6875` edge `0.214` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.6309` n `80` status `ready` deltaP `29.1667` edge `0.0248` maxDD `0.0`
- `market_context_high->index_24h` score `0.8335` n `80` status `ready` deltaP `12.0833` edge `0.0416` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.36` n `98` status `ready` deltaP `10.531` edge `0.0` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.2006` n `80` status `ready` deltaP `8.5764` edge `0.0057` maxDD `-1.7545`
- `market_context_high->metal_4h` score `-0.6835` n `92` status `ready` deltaP `-2.671` edge `0.0038` maxDD `-0.5561`
- `market_context_high->metal_1h` score `-0.6975` n `98` status `ready` deltaP `-3.6325` edge `-0.0054` maxDD `-0.785`
- `market_context_high->index_1h` score `-0.7034` n `98` status `ready` deltaP `-5.3067` edge `-0.0036` maxDD `-0.4295`
- `market_context_high->fx_4h` score `-0.9501` n `92` status `ready` deltaP `-0.5368` edge `-0.0088` maxDD `-1.3434`
- `market_context_high->commodity_1h` score `-1.124` n `98` status `ready` deltaP `-5.0073` edge `-0.0055` maxDD `-1.0494`
- `market_context_high->metal_24h` score `-1.3652` n `80` status `ready` deltaP `1.6667` edge `-0.0814` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.3817` n `92` status `ready` deltaP `-4.4804` edge `0.0564` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.5761` n `92` status `ready` deltaP `-15.2174` edge `0.0339` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8429` n `92` status `ready` deltaP `-10.1802` edge `0.0064` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.1169` n `98` status `ready` deltaP `-6.6815` edge `-0.0388` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-2.5954` n `92` status `ready` deltaP `4.0164` edge `0.1176` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-3.9258` n `98` status `ready` deltaP `-11.8233` edge `-0.0495` maxDD `-13.2394`
- `market_context_high->crypto_alt_1h` score `-5.6886` n `98` status `ready` deltaP `-15.2236` edge `-0.1162` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.0987` n `92` status `ready` deltaP `-13.6003` edge `-0.2765` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
