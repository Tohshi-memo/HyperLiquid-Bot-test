# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-27T08:52:33.108417+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `11528`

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

- `news_risk_high->unknown_24h` score `972.6665` n `61` status `ready` deltaP `6.7708` edge `81.0104` maxDD `0.0`
- `market_context_high->unknown_4h` score `54.9065` n `113` status `ready` deltaP `3.9256` edge `4.5583` maxDD `-0.3812`
- `market_context_high->equity_24h` score `8.0244` n `61` status `ready` deltaP `33.8371` edge `0.6849` maxDD `-17.009`
- `news_risk_high->unknown_1h` score `4.3862` n `74` status `ready` deltaP `-3.9569` edge `0.4195` maxDD `-1.2083`
- `market_context_high->index_24h` score `3.134` n `61` status `ready` deltaP `37.2723` edge `0.0532` maxDD `-1.2412`
- `market_context_high->equity_4h` score `1.9205` n `113` status `ready` deltaP `19.3692` edge `0.1417` maxDD `-6.1965`
- `news_risk_high->metal_24h` score `1.6388` n `61` status `ready` deltaP `29.1695` edge `-0.0168` maxDD `-0.2877`
- `news_risk_high->metal_4h` score `1.0767` n `74` status `ready` deltaP `20.1672` edge `-0.0015` maxDD `-0.4576`
- `news_risk_high->fx_4h` score `0.7525` n `74` status `ready` deltaP `17.4357` edge `0.0044` maxDD `-0.3012`
- `market_context_high->metal_24h` score `0.7066` n `61` status `ready` deltaP `11.1367` edge `0.1158` maxDD `-3.6233`
- `market_context_high->crypto_major_24h` score `0.6618` n `61` status `ready` deltaP `8.1284` edge `0.4395` maxDD `-26.7074`
- `news_risk_high->fx_1h` score `0.6389` n `74` status `ready` deltaP `11.5593` edge `0.002` maxDD `-0.0655`
- `market_context_high->metal_1h` score `0.5101` n `125` status `ready` deltaP `14.3605` edge `0.0088` maxDD `-0.9622`
- `market_context_high->crypto_alt_24h` score `0.5082` n `61` status `ready` deltaP `17.4636` edge `0.5281` maxDD `-40.3496`
- `market_context_high->metal_4h` score `0.4562` n `113` status `ready` deltaP `12.1667` edge `0.0194` maxDD `-2.3332`
- `market_context_high->index_4h` score `0.1194` n `113` status `ready` deltaP `6.3026` edge `0.0146` maxDD `-0.7333`
- `news_risk_high->metal_1h` score `0.0862` n `74` status `ready` deltaP `5.5713` edge `-0.0025` maxDD `-0.221`
- `market_context_high->index_1h` score `0.0493` n `125` status `ready` deltaP `11.0994` edge `0.0017` maxDD `-0.7271`
- `news_risk_high->crypto_alt_1h` score `-0.2859` n `74` status `ready` deltaP `5.4014` edge `0.0259` maxDD `-3.8849`
- `news_risk_high->index_1h` score `-0.3489` n `74` status `ready` deltaP `-2.4033` edge `-0.0015` maxDD `-0.1763`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
