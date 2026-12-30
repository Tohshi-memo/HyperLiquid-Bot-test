# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-30T02:37:36.390978+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12734`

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

- `risk_on_high->unknown_24h` score `390.8937` n `54` status `ready` deltaP `0.8666` edge `32.5687` maxDD `0.0`
- `risk_on_and_context->unknown_24h` score `390.8937` n `54` status `ready` deltaP `0.8666` edge `32.5687` maxDD `0.0`
- `news_risk_high->unknown_24h` score `384.9861` n `74` status `ready` deltaP `0.8666` edge `32.0764` maxDD `0.0`
- `market_context_high->unknown_24h` score `369.1425` n `221` status `ready` deltaP `0.8666` edge `30.7561` maxDD `0.0`
- `risk_on_high->unknown_4h` score `139.336` n `54` status `ready` deltaP `7.7744` edge `11.5595` maxDD `0.0`
- `risk_on_and_context->unknown_4h` score `139.336` n `54` status `ready` deltaP `7.7744` edge `11.5595` maxDD `0.0`
- `market_context_high->unknown_4h` score `99.6002` n `256` status `ready` deltaP `3.4775` edge `8.2941` maxDD `-0.3812`
- `news_risk_high->unknown_1h` score `14.0347` n `74` status `ready` deltaP `-6.8012` edge `1.2425` maxDD `-1.2083`
- `risk_on_high->fx_24h` score `4.0214` n `54` status `ready` deltaP `42.1047` edge `0.0677` maxDD `-0.0622`
- `risk_on_and_context->fx_24h` score `4.0214` n `54` status `ready` deltaP `42.1047` edge `0.0677` maxDD `-0.0622`
- `news_risk_high->commodity_24h` score `1.6088` n `74` status `ready` deltaP `25.1159` edge `0.2671` maxDD `-3.596`
- `news_risk_high->metal_24h` score `1.0992` n `74` status `ready` deltaP `24.0596` edge `-0.0277` maxDD `-0.2877`
- `risk_on_high->fx_4h` score `1.0466` n `54` status `ready` deltaP `17.2538` edge `0.0083` maxDD `-0.2218`
- `risk_on_and_context->fx_4h` score `1.0466` n `54` status `ready` deltaP `17.2538` edge `0.0083` maxDD `-0.2218`
- `news_risk_high->fx_4h` score `0.862` n `74` status `ready` deltaP `18.6552` edge `0.0054` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8027` n `74` status `ready` deltaP `16.0514` edge `0.0031` maxDD `-0.4576`
- `news_risk_high->fx_1h` score `0.7132` n `74` status `ready` deltaP `12.4575` edge `0.0022` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1391` n `74` status `ready` deltaP `6.3198` edge `-0.0007` maxDD `-0.221`
- `risk_on_high->fx_1h` score `-0.0775` n `54` status `ready` deltaP `5.3504` edge `0.0018` maxDD `-0.1253`
- `risk_on_and_context->fx_1h` score `-0.0775` n `54` status `ready` deltaP `5.3504` edge `0.0018` maxDD `-0.1253`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
