# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T08:07:33.189198+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11446`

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

- `news_risk_high->unknown_24h` score `958.2737` n `58` status `ready` deltaP `6.7708` edge `79.811` maxDD `0.0`
- `market_context_high->unknown_4h` score `53.5061` n `113` status `ready` deltaP `3.9256` edge `4.4416` maxDD `-0.3812`
- `market_context_high->equity_24h` score `8.2535` n `64` status `ready` deltaP `34.375` edge `0.7004` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.3814` n `74` status `ready` deltaP `-4.1066` edge `0.4201` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.2318` n `64` status `ready` deltaP `38.1944` edge `0.0552` maxDD `-1.2412`
- `news_risk_high->metal_24h` score `1.5586` n `58` status `ready` deltaP `28.4064` edge `-0.0184` maxDD `-0.2877`
- `market_context_high->equity_4h` score `1.517` n `113` status `ready` deltaP `17.1717` edge `0.1348` maxDD `-6.8289`
- `news_risk_high->metal_4h` score `1.0779` n `74` status `ready` deltaP `20.1672` edge `-0.0014` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7525` n `74` status `ready` deltaP `17.4357` edge `0.0044` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.7475` n `64` status `ready` deltaP `12.6736` edge `0.1108` maxDD `-3.6233`
- `news_risk_high->fx_1h` score `0.6377` n `74` status `ready` deltaP `11.5593` edge `0.0019` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.5101` n `125` status `ready` deltaP `14.3605` edge `0.0088` maxDD `-0.9622`
- `market_context_high->metal_4h` score `0.4526` n `113` status `ready` deltaP `12.1667` edge `0.0191` maxDD `-2.3332`
- `market_context_high->index_1h` score `0.1013` n `125` status `ready` deltaP `11.7497` edge `0.0017` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_4h` score `-0.0731` n `113` status `ready` deltaP `4.1051` edge `0.0141` maxDD `-0.7333`
- `news_risk_high->fx_24h` score `-0.1279` n `58` status `ready` deltaP `7.9263` edge `0.0098` maxDD `-0.323`
- `news_risk_high->crypto_alt_1h` score `-0.2937` n `74` status `ready` deltaP `5.2517` edge `0.0259` maxDD `-3.8849`
- `market_context_high->crypto_major_24h` score `-0.3528` n `64` status `ready` deltaP `5.7292` edge `0.3675` maxDD `-29.0743`
- `news_risk_high->index_1h` score `-0.3574` n `74` status `ready` deltaP `-2.553` edge `-0.0016` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
