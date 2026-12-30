# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T05:52:33.143613+00:00`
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

- `risk_on_high->unknown_24h` score `389.1766` n `54` status `ready` deltaP `0.8681` edge `32.4256` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.1766` n `54` status `ready` deltaP `0.8681` edge `32.4256` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.269` n `74` status `ready` deltaP `0.8681` edge `31.9333` maxDD `0.0`
- `market_context_high->unknown_24h` score `379.9546` n `219` status `ready` deltaP `0.8681` edge `31.6571` maxDD `0.0`
- `risk_on_high->unknown_4h` score `87.7332` n `54` status `ready` deltaP `7.4695` edge `7.2613` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `87.7332` n `54` status `ready` deltaP `7.4695` edge `7.2613` maxDD `0.0`
- `market_context_high->unknown_4h` score `51.3679` n `254` status `ready` deltaP `3.1388` edge `4.277` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `10.2754` n `79` status `ready` deltaP `-5.5825` edge `0.9211` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0437` n `54` status `ready` deltaP `42.1875` edge `0.069` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0437` n `54` status `ready` deltaP `42.1875` edge `0.069` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `1.5824` n `74` status `ready` deltaP `25.0891` edge `0.2639` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.5229` n `74` status `ready` deltaP `26.2059` edge `-0.0067` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.0418` n `54` status `ready` deltaP `17.2538` edge `0.0079` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0418` n `54` status `ready` deltaP `17.2538` edge `0.0079` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8572` n `74` status `ready` deltaP `18.6552` edge `0.005` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7313` n `74` status `ready` deltaP `15.5941` edge `0.0002` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.3087` n `79` status `ready` deltaP `9.8745` edge `0.0006` maxDD `-0.1481`
- `news_risk_high->metal_1h` score `0.2916` n `79` status `ready` deltaP `8.0516` edge `0.0073` maxDD `-0.221`
- `risk_on_high->unknown_1h` score `0.2358` n `54` status `ready` deltaP `-3.8478` edge `0.0723` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `0.2358` n `54` status `ready` deltaP `-3.8478` edge `0.0723` maxDD `-1.1601`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
