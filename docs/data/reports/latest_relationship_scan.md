# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T08:07:31.791617+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13110`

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

- `risk_on_high->unknown_24h` score `389.8138` n `54` status `ready` deltaP `0.8681` edge `32.4787` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.8138` n `54` status `ready` deltaP `0.8681` edge `32.4787` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.9062` n `74` status `ready` deltaP `0.8681` edge `31.9864` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.5918` n `219` status `ready` deltaP `0.8681` edge `31.7102` maxDD `0.0`
- `risk_on_high->unknown_4h` score `95.8884` n `54` status `ready` deltaP `7.4695` edge `7.9409` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `95.8884` n `54` status `ready` deltaP `7.4695` edge `7.9409` maxDD `0.0`
- `market_context_high->unknown_4h` score `59.5231` n `254` status `ready` deltaP `3.1388` edge `4.9566` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `28.3079` n `83` status `ready` deltaP `-5.0555` edge `2.4203` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0942` n `54` status `ready` deltaP `42.5347` edge `0.0709` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0942` n `54` status `ready` deltaP `42.5347` edge `0.0709` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `1.8999` n `74` status `ready` deltaP `27.7684` edge `0.0143` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.5926` n `74` status `ready` deltaP `25.0891` edge `0.2652` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1708` n `54` status `ready` deltaP `18.6258` edge `0.0095` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1708` n `54` status `ready` deltaP `18.6258` edge `0.0095` maxDD `-0.2218`
- `news_risk_high->metal_4h` score `0.8481` n `76` status `ready` deltaP `16.1987` edge `0.0059` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.8252` n `76` status `ready` deltaP `18.2847` edge `0.0048` maxDD `-0.3012`
- `news_risk_high->metal_1h` score `0.4358` n `83` status `ready` deltaP `10.2698` edge `0.011` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2563` n `83` status `ready` deltaP `9.0217` edge `0.0003` maxDD `-0.2065`
- `news_risk_high->crypto_major_1h` score `0.0428` n `83` status `ready` deltaP `4.0816` edge `0.0714` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `-0.0201` n `83` status `ready` deltaP `2.1283` edge `0.0827` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
