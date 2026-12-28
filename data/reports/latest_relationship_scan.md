# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T00:03:16.833784+00:00`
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

- `news_risk_high->unknown_24h` score `810.4164` n `74` status `ready` deltaP `2.4306` edge `67.5185` maxDD `0.0`
- `risk_on_high->unknown_4h` score `378.2558` n `36` status `ready` deltaP `11.4329` edge `31.4451` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `378.2558` n `36` status `ready` deltaP `11.4329` edge `31.4451` maxDD `0.0`
- `market_context_high->unknown_24h` score `200.2464` n `82` status `ready` deltaP `1.2111` edge `16.6835` maxDD `-0.0166`
- `market_context_high->unknown_4h` score `134.2182` n `162` status `ready` deltaP `5.8773` edge `11.1546` maxDD `-0.3812`
- `risk_on_high->unknown_1h` score `7.6524` n `48` status `ready` deltaP `5.1647` edge `0.6261` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `7.6524` n `48` status `ready` deltaP `5.1647` edge `0.6261` maxDD `-1.1601`
- `market_context_high->equity_24h` score `5.7569` n `82` status `ready` deltaP `29.9882` edge `0.5216` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `3.7141` n `82` status `ready` deltaP `13.9821` edge `0.2802` maxDD `-3.1127`
- `news_risk_high->unknown_1h` score `3.3098` n `74` status `ready` deltaP `-3.9569` edge `0.3298` maxDD `-1.2083`
- `market_context_high->crypto_alt_24h` score `2.9877` n `82` status `ready` deltaP `12.2248` edge `0.3574` maxDD `-10.1937`
- `market_context_high->index_24h` score `2.8294` n `82` status `ready` deltaP `35.1753` edge `0.0418` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.6073` n `82` status `ready` deltaP `17.3018` edge `0.0926` maxDD `-2.587`
- `news_risk_high->metal_4h` score `1.0502` n `74` status `ready` deltaP `19.1002` edge `0.0034` maxDD `-0.4576`
- `market_context_high->equity_4h` score `0.9172` n `162` status `ready` deltaP `12.756` edge `0.0997` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `0.8543` n `74` status `ready` deltaP `22.2128` edge `-0.0358` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.7015` n `74` status `ready` deltaP `16.9784` edge `0.0032` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.6724` n `74` status `ready` deltaP `12.0084` edge `0.0018` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.4923` n `162` status `ready` deltaP `11.3087` edge `0.0123` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.3383` n `162` status `ready` deltaP `13.6781` edge `0.012` maxDD `-2.3332`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
