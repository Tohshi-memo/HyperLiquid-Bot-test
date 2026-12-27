# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T17:52:26.261155+00:00`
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

- `news_risk_high->unknown_24h` score `898.0894` n `74` status `ready` deltaP `5.3819` edge `74.8049` maxDD `0.0`
- `market_context_high->unknown_4h` score `38.278` n `140` status `ready` deltaP `5.0043` edge `3.1654` maxDD `-0.3812`
- `market_context_high->crypto_alt_24h` score `7.7854` n `62` status `ready` deltaP `23.8744` edge `0.7277` maxDD `-16.0462`
- `market_context_high->equity_24h` score `7.0374` n `62` status `ready` deltaP `33.1541` edge `0.6072` maxDD `-17.009`
- `market_context_high->crypto_major_24h` score `6.1512` n `62` status `ready` deltaP `16.0843` edge `0.5649` maxDD `-9.7624`
- `market_context_high->index_24h` score `3.0222` n `62` status `ready` deltaP `36.8952` edge `0.0464` maxDD `-1.2412`
- `market_context_high->equity_4h` score `1.7069` n `140` status `ready` deltaP `18.6063` edge `0.1265` maxDD `-5.9976`
- `market_context_high->metal_24h` score `1.6759` n `62` status `ready` deltaP `17.0531` edge `0.12` maxDD `-3.1889`
- `news_risk_high->metal_24h` score `1.3055` n `74` status `ready` deltaP `25.8586` edge `-0.0225` maxDD `-0.2877`
- `news_risk_high->fx_4h` score `0.967` n `74` status `ready` deltaP `20.0272` edge `0.005` maxDD `-0.3012`
- `news_risk_high->metal_4h` score `0.9488` n `74` status `ready` deltaP `18.6429` edge `-0.002` maxDD `-0.4576`
- `market_context_high->metal_4h` score `0.7881` n `140` status `ready` deltaP `16.6159` edge `0.0174` maxDD `-2.3332`
- `news_risk_high->fx_1h` score `0.724` n `74` status `ready` deltaP `12.6072` edge `0.0021` maxDD `-0.0655`
- `market_context_high->index_4h` score `0.62` n `140` status `ready` deltaP `12.6655` edge `0.0139` maxDD `-0.7333`
- `market_context_high->metal_1h` score `0.5126` n `152` status `ready` deltaP `14.5564` edge `0.0077` maxDD `-0.9622`
- `news_risk_high->metal_1h` score `0.0535` n `74` status `ready` deltaP `4.9725` edge `-0.0027` maxDD `-0.221`
- `market_context_high->index_1h` score `0.0477` n `152` status `ready` deltaP `11.0345` edge `0.002` maxDD `-0.7271`
- `market_context_high->crypto_alt_4h` score `-0.089` n `140` status `ready` deltaP `6.372` edge `0.0781` maxDD `-6.2396`
- `market_context_high->fx_24h` score `-0.2654` n `62` status `ready` deltaP `4.8891` edge `0.0048` maxDD `-1.0474`
- `news_risk_high->index_1h` score `-0.373` n `74` status `ready` deltaP `-2.8524` edge `-0.0016` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
