# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T20:22:35.864786+00:00`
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

- `market_context_high->unknown_4h` score `17.0707` n `92` status `ready` deltaP `1.7895` edge `1.4173` maxDD `-0.2001`
- `market_context_high->equity_24h` score `3.2573` n `80` status `ready` deltaP `14.3403` edge `0.1955` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.7055` n `80` status `ready` deltaP `29.5139` edge `0.0287` maxDD `0.0`
- `market_context_high->index_24h` score `0.7865` n `80` status `ready` deltaP `11.7361` edge `0.04` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.3148` n `100` status `ready` deltaP `9.6467` edge `0.0001` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.1693` n `80` status `ready` deltaP `8.9236` edge `0.0074` maxDD `-1.7545`
- `market_context_high->metal_4h` score `-0.6835` n `92` status `ready` deltaP `-2.671` edge `0.0038` maxDD `-0.5561`
- `market_context_high->index_1h` score `-0.6917` n `100` status `ready` deltaP `-5.0958` edge `-0.0035` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.7441` n `100` status `ready` deltaP `-4.4012` edge `-0.0057` maxDD `-0.8283`
- `market_context_high->fx_4h` score `-0.9635` n `92` status `ready` deltaP `-0.6893` edge `-0.0089` maxDD `-1.3434`
- `market_context_high->commodity_1h` score `-1.1246` n `100` status `ready` deltaP `-4.7964` edge `-0.0056` maxDD `-1.1581`
- `market_context_high->equity_4h` score `-1.3755` n `92` status `ready` deltaP `-4.4804` edge `0.0572` maxDD `-6.9605`
- `market_context_high->metal_24h` score `-1.3816` n `80` status `ready` deltaP `1.6667` edge `-0.0835` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.5454` n `92` status `ready` deltaP `-14.9125` edge `0.0358` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.8508` n `92` status `ready` deltaP `-10.3327` edge `0.0064` maxDD `-0.984`
- `market_context_high->equity_1h` score `-2.0908` n `100` status `ready` deltaP `-6.491` edge `-0.0379` maxDD `-3.7783`
- `market_context_high->crypto_major_4h` score `-2.5962` n `92` status `ready` deltaP `4.0164` edge `0.1175` maxDD `-24.836`
- `market_context_high->crypto_major_1h` score `-4.013` n `100` status `ready` deltaP `-12.4491` edge `-0.0526` maxDD `-13.2394`
- `market_context_high->crypto_alt_1h` score `-5.7824` n `100` status `ready` deltaP `-15.8563` edge `-0.1198` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.1073` n `92` status `ready` deltaP `-13.6003` edge `-0.2776` maxDD `-52.6129`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
