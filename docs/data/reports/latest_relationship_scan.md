# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T01:07:33.290079+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12303`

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

- `news_risk_high->unknown_24h` score `796.2348` n `74` status `ready` deltaP `2.4306` edge `66.3367` maxDD `0.0`
- `risk_on_high->unknown_4h` score `306.0698` n `40` status `ready` deltaP `11.4329` edge `25.4296` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `306.0698` n `40` status `ready` deltaP `11.4329` edge `25.4296` maxDD `0.0`
- `market_context_high->unknown_24h` score `244.3293` n `86` status `ready` deltaP `1.2678` edge `20.3567` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `122.6657` n `166` status `ready` deltaP `6.0112` edge `10.191` maxDD `-0.3812`
- `market_context_high->equity_24h` score `5.0875` n `86` status `ready` deltaP `26.6553` edge `0.4922` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `3.3842` n `74` status `ready` deltaP `-3.8072` edge `0.335` maxDD `-1.2083`
- `market_context_high->index_24h` score `2.4567` n `86` status `ready` deltaP `32.1261` edge `0.0394` maxDD `-1.2412`
- `market_context_high->crypto_major_24h` score `1.8658` n `86` status `ready` deltaP `10.4086` edge `0.1937` maxDD `-5.2751`
- `market_context_high->metal_24h` score `1.2195` n `86` status `ready` deltaP `14.434` edge `0.0794` maxDD `-2.587`
- `news_risk_high->metal_4h` score `1.0526` n `74` status `ready` deltaP `19.1002` edge `0.0036` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.814` n `74` status `ready` deltaP `22.0392` edge `-0.038` maxDD `-0.2877`
- `market_context_high->equity_4h` score `0.7264` n `166` status `ready` deltaP `11.6551` edge `0.0953` maxDD `-5.9976`
- `news_risk_high->fx_1h` score `0.6449` n `74` status `ready` deltaP `11.709` edge `0.0015` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.6443` n `74` status `ready` deltaP `16.3686` edge `0.0025` maxDD `-0.3012`
- `market_context_high->crypto_alt_24h` score `0.5495` n `86` status `ready` deltaP `8.935` edge `0.2544` maxDD `-15.1207`
- `market_context_high->index_4h` score `0.4053` n `166` status `ready` deltaP `10.3567` edge `0.0114` maxDD `-0.7333`
- `risk_on_high->fx_4h` score `0.2645` n `40` status `ready` deltaP `12.6524` edge `0.003` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.2645` n `40` status `ready` deltaP `12.6524` edge `0.003` maxDD `-0.2748`
- `news_risk_high->metal_1h` score `0.1368` n `74` status `ready` deltaP `6.1701` edge `0.0` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
