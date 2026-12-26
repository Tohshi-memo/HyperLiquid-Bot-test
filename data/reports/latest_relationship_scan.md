# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-26T19:22:33.390899+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `12416`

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

- `news_risk_high->unknown_24h` score `1044.9531` n `32` status `ready` deltaP `8.8388` edge `87.0205` maxDD `0.0`
- `news_risk_high->unknown_1h` score `20.7313` n `74` status `ready` deltaP `-3.2084` edge `1.7766` maxDD `-1.2083`
- `news_risk_high->commodity_24h` score `4.7791` n `32` status `ready` deltaP `44.7032` edge `0.1125` maxDD `-0.3143`
- `news_risk_high->metal_24h` score `3.2855` n `32` status `ready` deltaP `43.1542` edge `-0.0139` maxDD `0.0`
- `news_risk_high->fx_24h` score `2.5491` n `32` status `ready` deltaP `32.3765` edge `0.0219` maxDD `-0.0254`
- `market_context_high->equity_24h` score `2.1007` n `115` status `ready` deltaP `14.7811` edge `0.4308` maxDD `-17.009`
- `market_context_high->index_24h` score `1.2927` n `115` status `ready` deltaP `19.6308` edge `0.0382` maxDD `-1.2412`
- `news_risk_high->metal_4h` score `1.2021` n `74` status `ready` deltaP `21.5392` edge `-0.0002` maxDD `-0.4576`
- `market_context_high->metal_24h` score `0.7697` n `115` status `ready` deltaP `12.7194` edge `0.0788` maxDD `-3.6233`
- `news_risk_high->fx_4h` score `0.6623` n `74` status `ready` deltaP `16.3686` edge `0.004` maxDD `-0.3012`
- `news_risk_high->fx_1h` score `0.5898` n `74` status `ready` deltaP `10.9605` edge `0.0019` maxDD `-0.0655`
- `news_risk_high->metal_1h` score `0.1897` n `74` status `ready` deltaP `7.5174` edge `-0.0022` maxDD `-0.221`
- `market_context_high->index_1h` score `-0.1902` n `126` status `ready` deltaP `6.9029` edge `0.0013` maxDD `-0.7365`
- `market_context_high->metal_1h` score `-0.2765` n `126` status `ready` deltaP `5.4368` edge `0.007` maxDD `-0.9622`
- `news_risk_high->crypto_alt_1h` score `-0.2882` n `74` status `ready` deltaP `5.2517` edge `0.0266` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.2944` n `74` status `ready` deltaP `-1.3554` edge `-0.0015` maxDD `-0.1763`
- `market_context_high->commodity_4h` score `-0.5745` n `120` status `ready` deltaP `8.9939` edge `-0.0027` maxDD `-2.8067`
- `market_context_high->index_4h` score `-0.6771` n `120` status `ready` deltaP `1.1382` edge `0.0113` maxDD `-0.7887`
- `news_risk_high->crypto_major_1h` score `-0.7151` n `74` status `ready` deltaP `1.8086` edge `-0.0087` maxDD `-5.2699`
- `market_context_high->fx_1h` score `-0.8246` n `126` status `ready` deltaP `-2.2313` edge `-0.0027` maxDD `-0.4246`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
