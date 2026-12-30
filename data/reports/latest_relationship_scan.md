# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T05:37:33.511570+00:00`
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

- `risk_on_high->unknown_24h` score `389.131` n `54` status `ready` deltaP `0.8681` edge `32.4218` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.131` n `54` status `ready` deltaP `0.8681` edge `32.4218` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.2234` n `74` status `ready` deltaP `0.8681` edge `31.9295` maxDD `0.0`
- `market_context_high->unknown_24h` score `379.909` n `219` status `ready` deltaP `0.8681` edge `31.6533` maxDD `0.0`
- `risk_on_high->unknown_4h` score `90.8868` n `54` status `ready` deltaP `7.4695` edge `7.5241` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `90.8868` n `54` status `ready` deltaP `7.4695` edge `7.5241` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.5215` n `254` status `ready` deltaP `3.1388` edge `4.5398` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `10.3626` n `78` status `ready` deltaP `-5.8421` edge `0.9301` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0413` n `54` status `ready` deltaP `42.1875` edge `0.0688` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0413` n `54` status `ready` deltaP `42.1875` edge `0.0688` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `1.584` n `74` status `ready` deltaP `25.0891` edge `0.2641` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.485` n `74` status `ready` deltaP `26.0322` edge `-0.0087` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.0284` n `54` status `ready` deltaP `17.1014` edge `0.0078` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0284` n `54` status `ready` deltaP `17.1014` edge `0.0078` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8438` n `74` status `ready` deltaP `18.5028` edge `0.0049` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7313` n `74` status `ready` deltaP `15.5941` edge `0.0002` maxDD `-0.4576`
- `risk_on_high->unknown_1h` score `0.3714` n `54` status `ready` deltaP `-3.8478` edge `0.0836` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `0.3714` n `54` status `ready` deltaP `-3.8478` edge `0.0836` maxDD `-1.1601`
- `news_risk_high->fx_1h` score `0.2809` n `78` status `ready` deltaP `9.339` edge `0.0006` maxDD `-0.1481`
- `news_risk_high->metal_1h` score `0.2515` n `78` status `ready` deltaP `7.581` edge `0.0053` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
