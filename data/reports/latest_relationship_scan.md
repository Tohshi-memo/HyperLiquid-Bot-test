# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T00:07:51.551664+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12342`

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

- `news_risk_high->unknown_24h` score `810.414` n `74` status `ready` deltaP `2.4306` edge `67.5183` maxDD `0.0`
- `risk_on_high->unknown_4h` score `378.3194` n `36` status `ready` deltaP `11.4329` edge `31.4504` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `378.3194` n `36` status `ready` deltaP `11.4329` edge `31.4504` maxDD `0.0`
- `market_context_high->unknown_24h` score `200.268` n `82` status `ready` deltaP `1.2111` edge `16.6853` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `134.229` n `162` status `ready` deltaP `5.8773` edge `11.1555` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `7.6428` n `48` status `ready` deltaP `5.1647` edge `0.6253` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `7.6428` n `48` status `ready` deltaP `5.1647` edge `0.6253` maxDD `-1.1601`
- `market_context_high->equity_24h` score `5.7617` n `82` status `ready` deltaP `29.9882` edge `0.522` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `3.6935` n `82` status `ready` deltaP `13.9821` edge `0.2795` maxDD `-3.1939`
- `news_risk_high->unknown_1h` score `3.311` n `74` status `ready` deltaP `-3.9569` edge `0.3299` maxDD `-1.2083`
- `market_context_high->crypto_alt_24h` score `2.97` n `82` status `ready` deltaP `12.2248` edge `0.3568` maxDD `-10.2636`
- `market_context_high->index_24h` score `2.833` n `82` status `ready` deltaP `35.1753` edge `0.0421` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.6073` n `82` status `ready` deltaP `17.3018` edge `0.0926` maxDD `-2.587`
- `news_risk_high->metal_4h` score `1.049` n `74` status `ready` deltaP `19.1002` edge `0.0033` maxDD `-0.4576`
- `market_context_high->equity_4h` score `0.9184` n `162` status `ready` deltaP `12.756` edge `0.0998` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `0.8531` n `74` status `ready` deltaP `22.2128` edge `-0.0359` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7015` n `74` status `ready` deltaP `16.9784` edge `0.0032` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.4947` n `162` status `ready` deltaP `11.3087` edge `0.0125` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.3371` n `162` status `ready` deltaP `13.6781` edge `0.0119` maxDD `-2.3332`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
