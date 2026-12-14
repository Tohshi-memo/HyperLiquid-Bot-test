# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-14T03:07:31.192139+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `112`

- Symbol pattern count: `10746`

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

- `news_risk_high->unknown_4h` score `718.1472` n `39` status `ready` deltaP `-0.2228` edge `59.8543` maxDD `-0.2437`
- `market_context_high->unknown_24h` score `557.4604` n `51` status `ready` deltaP `3.125` edge `46.4342` maxDD `0.0`
- `market_context_high->unknown_4h` score `228.9166` n `56` status `ready` deltaP `5.6838` edge `19.049` maxDD `-0.5073`
- `market_context_high->unknown_1h` score `71.5791` n `56` status `ready` deltaP `3.657` edge `5.9476` maxDD `-0.231`
- `market_context_high->equity_24h` score `15.6832` n `51` status `ready` deltaP `30.0347` edge `1.1067` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.5639` n `51` status `ready` deltaP `32.7308` edge `1.0215` maxDD `-0.7506`
- `market_context_high->crypto_major_24h` score `6.1213` n `51` status `ready` deltaP `14.5629` edge `0.6375` maxDD `-15.2918`
- `market_context_high->crypto_alt_4h` score `2.9846` n `56` status `ready` deltaP `13.0445` edge `0.2482` maxDD `-3.5821`
- `market_context_high->metal_24h` score `2.7574` n `51` status `ready` deltaP `18.75` edge `0.1518` maxDD `-1.0949`
- `market_context_high->index_24h` score `2.3253` n `51` status `ready` deltaP `21.1193` edge `0.0873` maxDD `-0.4126`
- `market_context_high->crypto_major_4h` score `2.1134` n `56` status `ready` deltaP `7.6437` edge `0.4855` maxDD `-13.5743`
- `market_context_high->metal_4h` score `1.6258` n `56` status `ready` deltaP `15.3092` edge `0.0582` maxDD `-0.3158`
- `market_context_high->crypto_alt_1h` score `1.6115` n `56` status `ready` deltaP `13.7083` edge `0.0855` maxDD `-2.0741`
- `market_context_high->fx_4h` score `1.5923` n `56` status `ready` deltaP `21.0366` edge `0.0191` maxDD `-0.1324`
- `news_risk_high->metal_4h` score `1.5873` n `39` status `ready` deltaP `21.0327` edge `0.0262` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `1.1803` n `39` status `ready` deltaP `18.9103` edge `0.0584` maxDD `-0.3182`
- `market_context_high->fx_24h` score `1.0962` n `51` status `ready` deltaP `23.2231` edge `0.0229` maxDD `-0.3081`
- `news_risk_high->fx_4h` score `0.8504` n `39` status `ready` deltaP `15.2674` edge `0.0037` maxDD `-0.1029`
- `market_context_high->crypto_major_1h` score `0.783` n `56` status `ready` deltaP `4.7477` edge `0.1366` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.3766` n `56` status `ready` deltaP `13.4409` edge `0.0015` maxDD `-1.4446`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
