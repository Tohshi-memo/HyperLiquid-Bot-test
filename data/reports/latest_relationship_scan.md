# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T10:22:25.554562+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11534`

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

- `news_risk_high->unknown_24h` score `994.0445` n `67` status `ready` deltaP `6.7708` edge `82.7919` maxDD `0.0`
- `market_context_high->unknown_4h` score `56.3813` n `113` status `ready` deltaP `3.9256` edge `4.6812` maxDD `-0.3812`
- `market_context_high->equity_24h` score `7.5067` n `55` status `ready` deltaP `32.5852` edge `0.6501` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `5.0844` n `55` status `ready` deltaP `23.933` edge `0.8498` maxDD `-24.6002`
- `news_risk_high->unknown_1h` score `4.277` n `74` status `ready` deltaP `-4.1066` edge `0.4114` maxDD `-1.2083`
- `market_context_high->crypto_major_24h` score `4.2348` n `55` status `ready` deltaP `13.8826` edge `0.7037` maxDD `-16.2666`
- `market_context_high->index_24h` score `2.9239` n `55` status `ready` deltaP `35.1262` edge `0.05` maxDD `-1.2412`
- `market_context_high->equity_4h` score `2.4639` n `113` status `ready` deltaP `23.7643` edge `0.1552` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.6883` n `67` status `ready` deltaP `29.6228` edge `-0.0157` maxDD `-0.2877`
- `market_context_high->metal_24h` score `1.1491` n `55` status `ready` deltaP `15.7829` edge `0.1373` maxDD `-3.2821`
- `news_risk_high->metal_4h` score `1.0755` n `74` status `ready` deltaP `20.1672` edge `-0.0016` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7513` n `74` status `ready` deltaP `17.4357` edge `0.0043` maxDD `-0.3012`
- `market_context_high->crypto_alt_4h` score `0.7246` n `113` status `ready` deltaP `9.6266` edge `0.1242` maxDD `-6.2396`
- `news_risk_high->fx_1h` score `0.6138` n `74` status `ready` deltaP `11.2599` edge `0.0019` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.5101` n `125` status `ready` deltaP `14.3605` edge `0.0088` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.4842` n `113` status `ready` deltaP `10.6978` edge `0.0157` maxDD `-0.7333`
- `market_context_high->metal_4h` score `0.461` n `113` status `ready` deltaP `12.1667` edge `0.0198` maxDD `-2.3332`
- `market_context_high->index_1h` score `0.2078` n `125` status `ready` deltaP `13.0503` edge `0.0019` maxDD `-0.7271`
- `market_context_high->fx_24h` score `0.169` n `55` status `ready` deltaP `12.942` edge `0.0095` maxDD `-1.2623`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
