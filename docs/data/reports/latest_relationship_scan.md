# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T13:22:38.794306+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8320`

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

- `market_context_high->equity_24h` score `6.6981` n `80` status `ready` deltaP `18.6806` edge `0.4533` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.2635` n `80` status `ready` deltaP `27.6042` edge `0.0046` maxDD `0.0`
- `market_context_high->index_24h` score `1.3977` n `80` status `ready` deltaP `16.0764` edge `0.062` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2426` n `92` status `ready` deltaP `8.3181` edge `-0.0003` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.447` n `92` status `ready` deltaP `-2.5449` edge `0.0059` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.559` n `92` status `ready` deltaP `-0.9763` edge `-0.0069` maxDD `-0.6603`
- `market_context_high->fx_24h` score `-0.5953` n `80` status `ready` deltaP `4.0625` edge `-0.0148` maxDD `-1.7545`
- `market_context_high->index_1h` score `-0.6378` n `92` status `ready` deltaP `-3.8206` edge `-0.0051` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.688` n `92` status `ready` deltaP `-2.5185` edge `0.0022` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-1.023` n `92` status `ready` deltaP `-1.299` edge `-0.0098` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-1.1421` n `80` status `ready` deltaP `1.6667` edge `-0.0528` maxDD `-1.3792`
- `market_context_high->equity_4h` score `-1.1487` n `92` status `ready` deltaP `-2.8036` edge `0.0751` maxDD `-6.9605`
- `market_context_high->commodity_4h` score `-1.6074` n `92` status `ready` deltaP `-15.3698` edge `0.0309` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.7977` n `92` status `ready` deltaP `-9.2656` edge `0.0061` maxDD `-0.984`
- `market_context_high->equity_1h` score `-1.9837` n `92` status `ready` deltaP `-4.0419` edge `-0.0453` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.2745` n `92` status `ready` deltaP `-8.546` edge `-0.0358` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-2.303` n `92` status `ready` deltaP `3.864` edge `0.1561` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5663` n `92` status `ready` deltaP `-13.4991` edge `-0.1175` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-8.7213` n `92` status `ready` deltaP `-12.8381` edge `-0.2332` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-9.5623` n `80` status `ready` deltaP `-19.7569` edge `-0.0769` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
