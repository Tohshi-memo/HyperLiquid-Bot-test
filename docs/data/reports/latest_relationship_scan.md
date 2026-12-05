# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-05T13:22:26.036434+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `3921`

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

- `market_context_high->unknown_4h` score `702.6037` n `61` status `ready` deltaP `2.1717` edge `58.5425` maxDD `-0.2004`
- `market_context_high->crypto_major_24h` score `56.6984` n `61` status `ready` deltaP `62.5` edge `4.3082` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `47.1929` n `61` status `ready` deltaP `56.7139` edge `3.5805` maxDD `-1.0683`
- `market_context_high->equity_24h` score `23.5033` n `61` status `ready` deltaP `31.7708` edge `1.7468` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `22.1729` n `61` status `ready` deltaP `50.4148` edge `1.5703` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `16.4397` n `61` status `ready` deltaP `39.7042` edge `1.1969` maxDD `-5.6626`
- `market_context_high->commodity_24h` score `8.3809` n `61` status `ready` deltaP `40.2237` edge `0.5226` maxDD `-3.3879`
- `market_context_high->equity_4h` score `6.9534` n `61` status `ready` deltaP `33.5716` edge `0.3835` maxDD `-1.229`
- `market_context_high->index_24h` score `5.0961` n `61` status `ready` deltaP `32.2917` edge `0.2094` maxDD `0.0`
- `market_context_high->crypto_major_1h` score `3.1417` n `61` status `ready` deltaP `11.7257` edge `0.308` maxDD `-7.2824`
- `market_context_high->index_4h` score `1.8117` n `61` status `ready` deltaP `19.2373` edge `0.0504` maxDD `-0.214`
- `market_context_high->crypto_alt_1h` score `1.6428` n `61` status `ready` deltaP `9.4876` edge `0.2471` maxDD `-5.6455`
- `market_context_high->commodity_4h` score `0.8112` n `61` status `ready` deltaP `9.0514` edge `0.0835` maxDD `-1.0997`
- `market_context_high->fx_1h` score `0.4194` n `61` status `ready` deltaP `12.0177` edge `0.002` maxDD `-0.2674`
- `market_context_high->index_1h` score `0.0652` n `61` status `ready` deltaP `6.7635` edge `0.0054` maxDD `-0.2714`
- `market_context_high->equity_1h` score `-0.2184` n `61` status `ready` deltaP `4.9671` edge `0.0326` maxDD `-3.0464`
- `market_context_high->fx_4h` score `-0.219` n `61` status `ready` deltaP `8.8614` edge `-0.0068` maxDD `-1.3089`
- `market_context_high->commodity_1h` score `-0.2217` n `61` status `ready` deltaP `3.8137` edge `0.0023` maxDD `-1.1581`
- `market_context_high->fx_24h` score `-0.5668` n `61` status `ready` deltaP `12.6053` edge `0.023` maxDD `-5.0429`
- `market_context_high->metal_4h` score `-1.7575` n `61` status `ready` deltaP `-15.8386` edge `-0.0432` maxDD `-2.1226`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
