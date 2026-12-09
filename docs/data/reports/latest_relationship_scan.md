# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-09T01:22:24.805020+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `5866`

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

- `news_risk_high->crypto_major_24h` score `90.7156` n `53` status `ready` deltaP `56.0633` edge `7.4273` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `71.7109` n `53` status `ready` deltaP `43.2979` edge `5.7344` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `16.5603` n `53` status `ready` deltaP `38.0896` edge `1.1433` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `15.4999` n `53` status `ready` deltaP `33.7609` edge `1.1298` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.2749` n `53` status `ready` deltaP `30.6748` edge `0.8147` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `7.4817` n `53` status `ready` deltaP `40.1467` edge `0.4062` maxDD `-0.6961`
- `news_risk_high->index_24h` score `5.4357` n `53` status `ready` deltaP `45.4042` edge `0.1645` maxDD `-0.1373`
- `news_risk_high->metal_24h` score `4.6233` n `53` status `ready` deltaP `43.7729` edge `0.0977` maxDD `-0.0059`
- `news_risk_high->commodity_4h` score `4.0621` n `53` status `ready` deltaP `42.985` edge `0.0762` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.8135` n `53` status `ready` deltaP `11.0948` edge `0.2889` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `2.7983` n `53` status `ready` deltaP `34.7533` edge `0.0198` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.409` n `53` status `ready` deltaP `5.2254` edge `0.1789` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.3963` n `53` status `ready` deltaP `18.4612` edge `0.0202` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.3823` n `53` status `ready` deltaP `21.4134` edge `0.0074` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `1.0155` n `53` status `ready` deltaP `4.6595` edge `0.1123` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1109` n `53` status `ready` deltaP `4.7763` edge `0.0043` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.2814` n `53` status `ready` deltaP `1.1242` edge `0.0003` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.3083` n `53` status `ready` deltaP `0.1949` edge `0.0307` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6189` n `53` status `ready` deltaP `-4.717` edge `-0.0016` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.5428` n `53` status `ready` deltaP `-8.792` edge `0.0` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
