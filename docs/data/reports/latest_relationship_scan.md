# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-28T11:37:35.160882+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11794`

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

- `news_risk_high->unknown_24h` score `628.8944` n `74` status `ready` deltaP `2.0797` edge `52.394` maxDD `0.0`
- `market_context_high->unknown_24h` score `554.2318` n `128` status `ready` deltaP `1.2985` edge `46.1817` maxDD `-0.0166`
- `risk_on_high->unknown_4h` score `141.0609` n `58` status `ready` deltaP `10.0457` edge `11.6881` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `141.0609` n `58` status `ready` deltaP `10.0457` edge `11.6881` maxDD `0.0`
- `market_context_high->unknown_4h` score `44.4875` n `208` status `ready` deltaP `5.7188` edge `3.6781` maxDD `-0.3812`
- `news_risk_high->metal_4h` score `1.0203` n `74` status `ready` deltaP `18.4273` edge `0.0054` maxDD `-0.4576`
- `news_risk_high->metal_24h` score `0.7199` n `74` status `ready` deltaP `22.1532` edge `-0.0466` maxDD `-0.2877`
- `news_risk_high->unknown_1h` score `0.6172` n `74` status `ready` deltaP `-5.3042` edge `0.1144` maxDD `-1.2083`
- `news_risk_high->fx_1h` score `0.4916` n `74` status `ready` deltaP `9.9126` edge `0.0007` maxDD `-0.0655`
- `news_risk_high->fx_4h` score `0.484` n `74` status `ready` deltaP `14.7702` edge `-0.0002` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.1516` n `74` status `ready` deltaP `6.4695` edge `-0.0001` maxDD `-0.221`
- `risk_on_high->fx_4h` score `0.0397` n `58` status `ready` deltaP `8.8988` edge `-0.0008` maxDD `-0.2748`
- `risk_on_and_context->fx_4h` score `0.0397` n `58` status `ready` deltaP `8.8988` edge `-0.0008` maxDD `-0.2748`
- `news_risk_high->commodity_24h` score `-0.1721` n `74` status `ready` deltaP `11.5977` edge `0.1289` maxDD `-3.596`
- `market_context_high->index_1h` score `-0.1963` n `219` status `ready` deltaP `7.2198` edge `0.0` maxDD `-0.8642`
- `market_context_high->fx_24h` score `-0.2282` n `128` status `ready` deltaP `10.2511` edge `0.0174` maxDD `-1.0474`
- `risk_on_high->fx_1h` score `-0.2324` n `58` status `ready` deltaP `2.5501` edge `0.0006` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.2324` n `58` status `ready` deltaP `2.5501` edge `0.0006` maxDD `-0.1253`
- `news_risk_high->index_1h` score `-0.3224` n `74` status `ready` deltaP `-2.1039` edge `-0.0001` maxDD `-0.1763`
- `news_risk_high->crypto_alt_1h` score `-0.3256` n `74` status `ready` deltaP `4.5032` edge `0.0268` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
