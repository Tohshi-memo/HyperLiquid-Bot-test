# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T18:52:27.065769+00:00`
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

- `news_risk_high->unknown_24h` score `884.1786` n `74` status `ready` deltaP `4.6875` edge `73.6503` maxDD `0.0`
- `market_context_high->unknown_4h` score `70.2363` n `144` status `ready` deltaP `5.1829` edge `5.8274` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `7.2094` n `64` status `ready` deltaP `23.7847` edge `0.6803` maxDD `-16.0462`
- `market_context_high->equity_24h` score `6.9411` n `64` status `ready` deltaP `32.9861` edge `0.6003` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `5.6305` n `64` status `ready` deltaP `16.1458` edge `0.5211` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0043` n `64` status `ready` deltaP `36.8056` edge `0.0455` maxDD `-1.2412`
- `market_context_high->equity_4h` score `1.6251` n `144` status `ready` deltaP `18.0048` edge `0.1237` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.62` n `64` status `ready` deltaP `17.0139` edge `0.1156` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.2248` n `74` status `ready` deltaP `25.1642` edge `-0.0246` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.9414` n `74` status `ready` deltaP `19.7223` edge `0.0049` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.9208` n `74` status `ready` deltaP `18.338` edge `-0.0023` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.8229` n `144` status `ready` deltaP `17.0054` edge `0.0177` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.7359` n `74` status `ready` deltaP `12.7569` edge `0.0021` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.6383` n `144` status `ready` deltaP `12.9234` edge `0.0137` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5613` n `156` status `ready` deltaP `15.1658` edge `0.0077` maxDD `-0.9622`
- `market_context_high->index_1h` score `0.0641` n `156` status `ready` deltaP `11.2391` edge `0.002` maxDD `-0.7271`
- `news_risk_high->metal_1h` score `0.0449` n `74` status `ready` deltaP `4.8228` edge `-0.0028` maxDD `-0.221`
- `market_context_high->crypto_alt_4h` score `-0.0715` n `144` status `ready` deltaP `6.4702` edge `0.0789` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.3712` n `64` status `ready` deltaP `3.125` edge `0.003` maxDD `-1.0474`
- `news_risk_high->index_1h` score `-0.3808` n `74` status `ready` deltaP `-3.0021` edge `-0.0016` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
