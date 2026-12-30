# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T07:52:54.189338+00:00`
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

- `risk_on_high->unknown_24h` score `389.7238` n `54` status `ready` deltaP `0.8681` edge `32.4712` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `389.7238` n `54` status `ready` deltaP `0.8681` edge `32.4712` maxDD `0.0`
- `news_risk_high->unknown_24h` score `383.8162` n `74` status `ready` deltaP `0.8681` edge `31.9789` maxDD `0.0`
- `market_context_high->unknown_24h` score `380.5018` n `219` status `ready` deltaP `0.8681` edge `31.7027` maxDD `0.0`
- `risk_on_high->unknown_4h` score `93.1968` n `54` status `ready` deltaP `7.4695` edge `7.7166` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `93.1968` n `54` status `ready` deltaP `7.4695` edge `7.7166` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.8315` n `254` status `ready` deltaP `3.1388` edge `4.7323` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `29.5883` n `83` status `ready` deltaP `-5.0555` edge `2.527` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.078` n `54` status `ready` deltaP `42.3611` edge `0.0707` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.078` n `54` status `ready` deltaP `42.3611` edge `0.0707` maxDD `-0.0622`
- `news_risk_high->metal_24h` score `1.8572` n `74` status `ready` deltaP `27.5947` edge `0.0119` maxDD `-0.2877`
- `news_risk_high->commodity_24h` score `1.5918` n `74` status `ready` deltaP `25.0891` edge `0.2651` maxDD `-3.596`
- `risk_on_high->fx_4h` score `1.1574` n `54` status `ready` deltaP `18.4733` edge `0.0094` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.1574` n `54` status `ready` deltaP `18.4733` edge `0.0094` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.8902` n `75` status `ready` deltaP `18.9918` edge `0.0055` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.7906` n `75` status `ready` deltaP `15.9004` edge `0.0031` maxDD `-0.4576`
- `news_risk_high->metal_1h` score `0.4257` n `83` status `ready` deltaP `10.1201` edge `0.0107` maxDD `-0.221`
- `news_risk_high->fx_1h` score `0.2563` n `83` status `ready` deltaP `9.0217` edge `0.0003` maxDD `-0.2065`
- `news_risk_high->crypto_major_1h` score `0.0356` n `83` status `ready` deltaP `4.0816` edge `0.0708` maxDD `-5.2699`
- `news_risk_high->crypto_alt_1h` score `-0.0189` n `83` status `ready` deltaP `2.1283` edge `0.0828` maxDD `-3.8849`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
