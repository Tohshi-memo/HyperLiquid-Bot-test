# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T19:22:28.169151+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `13002`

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

- `news_risk_high->unknown_24h` score `877.2796` n `74` status `ready` deltaP `4.3403` edge `73.0777` maxDD `0.0`
- `market_context_high->unknown_4h` score `91.0595` n `146` status `ready` deltaP `5.2685` edge `7.5621` maxDD `-0.3812`
- `market_context_high->equity_24h` score `6.9245` n `66` status `ready` deltaP `33.3175` edge `0.5967` maxDD `-17.009`
- `market_context_high->crypto_alt_24h` score `6.8347` n `66` status `ready` deltaP `24.0057` edge `0.6476` maxDD `-16.0462`
- `market_context_high->crypto_major_24h` score `5.3559` n `66` status `ready` deltaP `16.5088` edge `0.4958` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0171` n `66` status `ready` deltaP `37.0265` edge `0.0451` maxDD `-1.2412`
- `market_context_high->metal_24h` score `1.6234` n `66` status `ready` deltaP `17.2822` edge `0.1141` maxDD `-3.1889`
- `market_context_high->equity_4h` score `1.5588` n `146` status `ready` deltaP `17.4908` edge `0.1216` maxDD `-5.9976`
- `news_risk_high->metal_24h` score `1.1802` n `74` status `ready` deltaP `24.817` edge `-0.026` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.9158` n `74` status `ready` deltaP `19.4174` edge `0.0048` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.8928` n `74` status `ready` deltaP `18.0331` edge `-0.0026` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.8335` n `146` status `ready` deltaP `17.0335` edge `0.0184` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.5846` n `158` status `ready` deltaP `15.3813` edge `0.0082` maxDD `-0.9622`
- `market_context_high->index_4h` score `0.5636` n `146` status `ready` deltaP `12.0197` edge `0.0135` maxDD `-0.7333`
- `market_context_high->index_1h` score `0.0791` n `158` status `ready` deltaP `11.4265` edge `0.002` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0356` n `74` status `ready` deltaP `4.6731` edge `-0.003` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.0616` n `146` status `ready` deltaP `6.7742` edge `0.0777` maxDD `-6.2396`
- `news_risk_high->crypto_alt_1h` score `-0.3934` n `74` status `ready` deltaP `4.0541` edge `0.0211` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3963` n `74` status `ready` deltaP `-3.3015` edge `-0.0016` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
