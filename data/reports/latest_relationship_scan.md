# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-29T10:37:25.862272+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `88`

- Symbol pattern count: `9039`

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

- `market_context_high->equity_24h` score `1.3765` n `51` status `ready` deltaP `10.1512` edge `0.0667` maxDD `-0.2397`
- `market_context_high->fx_1h` score `0.5185` n `82` status `ready` deltaP `9.6064` edge `0.0013` maxDD `-0.1042`
- `market_context_high->metal_24h` score `0.2513` n `51` status `ready` deltaP `12.5817` edge `-0.014` maxDD `-0.5814`
- `market_context_high->commodity_24h` score `0.2236` n `51` status `ready` deltaP `28.1148` edge `-0.0031` maxDD `-10.1198`
- `market_context_high->fx_24h` score `0.1997` n `51` status `ready` deltaP `10.0593` edge `-0.0011` maxDD `-0.8958`
- `market_context_high->fx_4h` score `0.0973` n `72` status `ready` deltaP `6.0298` edge `0.0075` maxDD `-0.1673`
- `market_context_high->index_24h` score `-0.0212` n `51` status `ready` deltaP `7.8942` edge `-0.0017` maxDD `-0.2158`
- `market_context_high->metal_1h` score `-0.3131` n `82` status `ready` deltaP `1.1976` edge `-0.0012` maxDD `-0.4205`
- `market_context_high->metal_4h` score `-0.4377` n `72` status `ready` deltaP `3.8618` edge `0.01` maxDD `-0.4441`
- `market_context_high->commodity_1h` score `-0.4805` n `82` status `ready` deltaP `-3.0597` edge `0.0059` maxDD `-0.4347`
- `market_context_high->index_1h` score `-0.7718` n `82` status `ready` deltaP `-6.2473` edge `-0.0061` maxDD `-0.4295`
- `market_context_high->equity_1h` score `-1.1104` n `82` status `ready` deltaP `-2.0739` edge `-0.0399` maxDD `-3.7568`
- `market_context_high->commodity_4h` score `-2.1331` n `72` status `ready` deltaP `-17.8015` edge `0.003` maxDD `-2.9572`
- `market_context_high->crypto_major_1h` score `-2.4566` n `82` status `ready` deltaP `-8.0875` edge `-0.0668` maxDD `-12.8719`
- `market_context_high->equity_4h` score `-3.5201` n `72` status `ready` deltaP `-16.023` edge `-0.1408` maxDD `-6.9605`
- `market_context_high->index_4h` score `-4.0529` n `72` status `ready` deltaP `-21.4261` edge `-0.0201` maxDD `-0.984`
- `market_context_high->crypto_alt_1h` score `-5.4769` n `82` status `ready` deltaP `-11.0633` edge `-0.1353` maxDD `-16.1213`
- `market_context_high->crypto_major_4h` score `-8.5351` n `72` status `ready` deltaP `-7.8083` edge `-0.2087` maxDD `-22.7068`
- `market_context_high->crypto_alt_4h` score `-18.3087` n `72` status `ready` deltaP `-27.8624` edge `-0.5805` maxDD `-49.4247`
- `market_context_high->crypto_major_24h` score `-22.307` n `51` status `ready` deltaP `-35.9273` edge `-0.7561` maxDD `-54.3972`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
