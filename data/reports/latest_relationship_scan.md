# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T14:37:31.923393+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9075`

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

- `market_context_high->equity_24h` score `1.6872` n `65` status `ready` deltaP `15.2191` edge `0.0588` maxDD `-0.2397`
- `market_context_high->fx_24h` score `0.4436` n `65` status `ready` deltaP `13.3707` edge `0.0081` maxDD `-0.8958`
- `market_context_high->index_24h` score `0.3828` n `65` status `ready` deltaP `12.6149` edge `0.0005` maxDD `-0.2158`
- `market_context_high->commodity_24h` score `0.3101` n `65` status `ready` deltaP `28.2933` edge `0.0068` maxDD `-10.1198`
- `market_context_high->fx_1h` score `0.2462` n `87` status `ready` deltaP `7.9204` edge `0.0009` maxDD `-0.1042`
- `market_context_high->fx_4h` score `0.079` n `86` status `ready` deltaP `5.9664` edge `0.0064` maxDD `-0.1673`
- `market_context_high->metal_4h` score `-0.3354` n `86` status `ready` deltaP `3.3927` edge `0.008` maxDD `-0.5561`
- `market_context_high->commodity_1h` score `-0.3473` n `87` status `ready` deltaP `-0.7244` edge `0.0074` maxDD `-0.4347`
- `market_context_high->metal_1h` score `-0.3831` n `87` status `ready` deltaP `1.1735` edge `-0.0011` maxDD `-0.4674`
- `market_context_high->index_1h` score `-0.6625` n `87` status `ready` deltaP `-4.2209` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_24h` score `-0.9287` n `65` status `ready` deltaP `2.6362` edge `-0.0319` maxDD `-1.3792`
- `market_context_high->equity_1h` score `-1.0721` n `87` status `ready` deltaP `-1.1683` edge `-0.0366` maxDD `-3.7783`
- `market_context_high->index_4h` score `-2.1033` n `86` status `ready` deltaP `-12.8474` edge `-0.0092` maxDD `-0.984`
- `market_context_high->crypto_major_1h` score `-2.2898` n `87` status `ready` deltaP `-6.7709` edge `-0.0496` maxDD `-13.2394`
- `market_context_high->commodity_4h` score `-2.376` n `86` status `ready` deltaP `-22.3235` edge `0.002` maxDD `-2.9572`
- `market_context_high->equity_4h` score `-3.9373` n `86` status `ready` deltaP `-9.1108` edge `-0.0637` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.1279` n `86` status `ready` deltaP `-1.6803` edge `-0.0409` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5296` n `87` status `ready` deltaP `-10.6253` edge `-0.1336` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-15.6863` n `86` status `ready` deltaP `-19.179` edge `-0.38` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-21.8382` n `65` status `ready` deltaP `-30.9936` edge `-0.5959` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
