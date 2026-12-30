# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T06:37:41.423551+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12894`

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

- `risk_on_high->unknown_24h` score `389.2882` n `54` status `ready` deltaP `0.8681` edge `32.4349` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.2882` n `54` status `ready` deltaP `0.8681` edge `32.4349` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.3806` n `74` status `ready` deltaP `0.8681` edge `31.9426` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.0662` n `219` status `ready` deltaP `0.8681` edge `31.6664` maxDD `0.0`
- `risk_on_high->unknown_4h` score `87.7248` n `54` status `ready` deltaP `7.4695` edge `7.2606` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `87.7248` n `54` status `ready` deltaP `7.4695` edge `7.2606` maxDD `0.0`
- `market_context_high->unknown_4h` score `51.3595` n `254` status `ready` deltaP `3.1388` edge `4.2763` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `19.7031` n `82` status `ready` deltaP `-4.9912` edge `1.7028` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0509` n `54` status `ready` deltaP `42.1875` edge `0.0696` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0509` n `54` status `ready` deltaP `42.1875` edge `0.0696` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `1.6426` n `74` status `ready` deltaP `26.7267` edge `-0.0002` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.5871` n `74` status `ready` deltaP `25.0891` edge `0.2645` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.0856` n `54` status `ready` deltaP `17.7111` edge `0.0085` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0856` n `54` status `ready` deltaP `17.7111` edge `0.0085` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.901` n `74` status `ready` deltaP `19.1125` edge `0.0056` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7337` n `74` status `ready` deltaP `15.5941` edge `0.0004` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.3723` n `82` status `ready` deltaP `9.2449` edge `0.0097` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2712` n `82` status `ready` deltaP `9.2632` edge `0.0003` maxDD `-0.1827`
- `news_risk_high->crypto_major_1h` score `0.0154` n `82` status `ready` deltaP `4.0237` edge `0.0695` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `0.0137` n `82` status `ready` deltaP `2.3551` edge `0.084` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
