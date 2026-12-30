# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T04:52:31.431248+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12954`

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

- `risk_on_high->unknown_24h` score `389.233` n `54` status `ready` deltaP `0.8681` edge `32.4303` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.233` n `54` status `ready` deltaP `0.8681` edge `32.4303` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.3254` n `74` status `ready` deltaP `0.8681` edge `31.938` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.011` n `219` status `ready` deltaP `0.8681` edge `31.6618` maxDD `0.0`
- `risk_on_high->unknown_4h` score `111.666` n `54` status `ready` deltaP `7.4695` edge `9.2557` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `111.666` n `54` status `ready` deltaP `7.4695` edge `9.2557` maxDD `0.0`
- `market_context_high->unknown_4h` score `75.3007` n `254` status `ready` deltaP `3.1388` edge `6.2714` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `13.2417` n `75` status `ready` deltaP `-6.6626` edge `1.1755` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0226` n `54` status `ready` deltaP `42.0138` edge `0.0684` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0226` n `54` status `ready` deltaP `42.0138` edge `0.0684` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `1.5879` n `74` status `ready` deltaP `25.0891` edge `0.2646` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.3786` n `74` status `ready` deltaP `25.5114` edge `-0.0141` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `0.9895` n `54` status `ready` deltaP `16.6441` edge `0.0076` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `0.9895` n `54` status `ready` deltaP `16.6441` edge `0.0076` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8049` n `74` status `ready` deltaP `18.0455` edge `0.0047` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7385` n `74` status `ready` deltaP `15.5941` edge `0.0008` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.6419` n `75` status `ready` deltaP `11.6467` edge `0.0017` maxDD `-0.068`
- `risk_on_high->unknown_1h` score `0.6174` n `54` status `ready` deltaP `-3.8478` edge `0.1041` maxDD `-1.1601`
- `risk_on_and_context->unknown_1h` score `0.6174` n `54` status `ready` deltaP `-3.8478` edge `0.1041` maxDD `-1.1601`
- `news_risk_high->metal_1h` score `0.1476` n `75` status `ready` deltaP `6.5429` edge `-0.0011` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
