# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-06T00:37:27.580075+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `48`

- Symbol pattern count: `4227`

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

- `market_context_high->unknown_4h` score `993.3347` n `51` status `ready` deltaP `3.6585` edge `82.7535` maxDD `0.0`
- `market_context_high->unknown_1h` score `228.9434` n `51` status `ready` deltaP `3.7131` edge `19.0625` maxDD `-0.3575`
- `market_context_high->crypto_major_24h` score `68.1068` n `51` status `ready` deltaP `69.4444` edge `5.2126` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `59.0302` n `51` status `ready` deltaP `65.2778` edge `4.484` maxDD `0.0`
- `market_context_high->equity_24h` score `28.0492` n `51` status `ready` deltaP `38.1944` edge `2.0828` maxDD `0.0`
- `market_context_high->crypto_major_4h` score `24.4721` n `51` status `ready` deltaP `49.7998` edge `1.766` maxDD `-3.3591`
- `market_context_high->crypto_alt_4h` score `19.2129` n `51` status `ready` deltaP `45.2057` edge `1.3575` maxDD `-3.2901`
- `market_context_high->equity_4h` score `7.9923` n `51` status `ready` deltaP `35.6229` edge `0.4564` maxDD `-1.229`
- `market_context_high->commodity_24h` score `6.1397` n `51` status `ready` deltaP `41.0539` edge `0.6058` maxDD `-3.3879`
- `market_context_high->index_24h` score `6.1272` n `51` status `ready` deltaP `39.9306` edge `0.2444` maxDD `0.0`
- `news_risk_high->fx_4h` score `3.3078` n `35` status `ready` deltaP `38.1925` edge `0.031` maxDD `-0.1304`
- `news_risk_high->crypto_alt_4h` score `2.7845` n `35` status `ready` deltaP `15.9059` edge `0.491` maxDD `-14.8704`
- `market_context_high->index_4h` score `2.0165` n `51` status `ready` deltaP `20.373` edge `0.0599` maxDD `-0.214`
- `market_context_high->crypto_major_1h` score `1.9489` n `51` status `ready` deltaP `10.5906` edge `0.2996` maxDD `-6.9613`
- `market_context_high->crypto_alt_1h` score `1.441` n `51` status `ready` deltaP `7.2825` edge `0.2327` maxDD `-5.387`
- `news_risk_high->crypto_major_1h` score `0.5252` n `47` status `ready` deltaP `4.6248` edge `0.1649` maxDD `-8.2723`
- `market_context_high->commodity_4h` score `0.4435` n `51` status `ready` deltaP `5.5954` edge `0.0759` maxDD `-1.0997`
- `news_risk_high->crypto_alt_1h` score `0.4297` n `47` status `ready` deltaP `-3.1055` edge `0.1695` maxDD `-6.039`
- `market_context_high->fx_1h` score `0.3251` n `51` status `ready` deltaP `8.1807` edge `0.0009` maxDD `-0.2674`
- `news_risk_high->metal_1h` score `0.0789` n `47` status `ready` deltaP `6.2492` edge `-0.0003` maxDD `-0.1665`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
