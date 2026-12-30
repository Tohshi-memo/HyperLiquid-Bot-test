# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T05:22:31.469165+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12918`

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

- `risk_on_high->unknown_24h` score `389.167` n `54` status `ready` deltaP `0.8681` edge `32.4248` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.167` n `54` status `ready` deltaP `0.8681` edge `32.4248` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.2594` n `74` status `ready` deltaP `0.8681` edge `31.9325` maxDD `0.0`
- `market_context_high->unknown_24h` score `379.945` n `219` status `ready` deltaP `0.8681` edge `31.6563` maxDD `0.0`
- `risk_on_high->unknown_4h` score `97.7868` n `54` status `ready` deltaP `7.4695` edge `8.0991` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `97.7868` n `54` status `ready` deltaP `7.4695` edge `8.0991` maxDD `0.0`
- `market_context_high->unknown_4h` score `61.4215` n `254` status `ready` deltaP `3.1388` edge `5.1148` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `11.3277` n `77` status `ready` deltaP `-6.1085` edge `1.0123` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0262` n `54` status `ready` deltaP `42.0138` edge `0.0687` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0262` n `54` status `ready` deltaP `42.0138` edge `0.0687` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `1.5848` n `74` status `ready` deltaP `25.0891` edge `0.2642` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.4495` n `74` status `ready` deltaP `25.8586` edge `-0.0105` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.015` n `54` status `ready` deltaP `16.9489` edge `0.0077` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.015` n `54` status `ready` deltaP `16.9489` edge `0.0077` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8304` n `74` status `ready` deltaP `18.3503` edge `0.0048` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7325` n `74` status `ready` deltaP `15.5941` edge `0.0003` maxDD `-0.4576`
- `risk_on_high->unknown_1h` score `0.4038` n `54` status `ready` deltaP `-3.8478` edge `0.0863` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `0.4038` n `54` status `ready` deltaP `-3.8478` edge `0.0863` maxDD `-1.1601`
- `news_risk_high->fx_1h` score `0.3243` n `77` status `ready` deltaP `10.0883` edge `0.0009` maxDD `-0.1263`
- `news_risk_high->metal_1h` score `0.2139` n `77` status `ready` deltaP `7.2479` edge `0.0027` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
