# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T05:07:34.696798+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12906`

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

- `risk_on_high->unknown_24h` score `389.203` n `54` status `ready` deltaP `0.8681` edge `32.4278` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.203` n `54` status `ready` deltaP `0.8681` edge `32.4278` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.2954` n `74` status `ready` deltaP `0.8681` edge `31.9355` maxDD `0.0`
- `market_context_high->unknown_24h` score `379.981` n `219` status `ready` deltaP `0.8681` edge `31.6593` maxDD `0.0`
- `risk_on_high->unknown_4h` score `104.7468` n `54` status `ready` deltaP `7.4695` edge `8.6791` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `104.7468` n `54` status `ready` deltaP `7.4695` edge `8.6791` maxDD `0.0`
- `market_context_high->unknown_4h` score `68.3815` n `254` status `ready` deltaP `3.1388` edge `5.6948` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `11.7822` n `76` status `ready` deltaP `-6.3819` edge `1.052` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0238` n `54` status `ready` deltaP `42.0138` edge `0.0685` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0238` n `54` status `ready` deltaP `42.0138` edge `0.0685` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `1.5871` n `74` status `ready` deltaP `25.0891` edge `0.2645` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.4152` n `74` status `ready` deltaP `25.685` edge `-0.0122` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.0017` n `54` status `ready` deltaP `16.7965` edge `0.0076` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0017` n `54` status `ready` deltaP `16.7965` edge `0.0076` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8171` n `74` status `ready` deltaP `18.1979` edge `0.0047` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7361` n `74` status `ready` deltaP `15.5941` edge `0.0006` maxDD `-0.4576`
- `risk_on_high->unknown_1h` score `0.5682` n `54` status `ready` deltaP `-3.8478` edge `0.1` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `0.5682` n `54` status `ready` deltaP `-3.8478` edge `0.1` maxDD `-1.1601`
- `news_risk_high->fx_1h` score `0.3685` n `76` status `ready` deltaP `10.8572` edge `0.0012` maxDD `-0.1068`
- `news_risk_high->metal_1h` score `0.1788` n `76` status `ready` deltaP `6.902` edge `0.0005` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
