# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T23:52:25.861803+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9864`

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

- `market_context_high->unknown_24h` score `939.1614` n `33` status `ready` deltaP `2.2569` edge `78.2484` maxDD `0.0`
- `market_context_high->unknown_4h` score `185.7222` n `52` status `ready` deltaP `4.4793` edge `15.4575` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.5532` n `33` status `ready` deltaP `40.625` edge `2.1086` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `14.6135` n `33` status `ready` deltaP `36.0322` edge `0.9846` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `4.8869` n `33` status `ready` deltaP `14.757` edge `0.5555` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.3491` n `52` status `ready` deltaP `15.8419` edge `0.2242` maxDD `-2.0577`
- `market_context_high->fx_24h` score `2.969` n `33` status `ready` deltaP `36.0007` edge `0.0446` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.7237` n `33` status `ready` deltaP `19.6812` edge `0.1345` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.5006` n `52` status `ready` deltaP `9.8617` edge `0.4614` maxDD `-10.5245`
- `market_context_high->fx_4h` score `2.0553` n `52` status `ready` deltaP `27.1107` edge `0.0217` maxDD `-0.1598`
- `market_context_high->metal_4h` score `2.0395` n `52` status `ready` deltaP `19.5708` edge `0.0601` maxDD `-0.3158`
- `market_context_high->metal_24h` score `1.7031` n `33` status `ready` deltaP `12.2791` edge `0.1835` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.9069` n `52` status `ready` deltaP `8.4408` edge `0.0619` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3011` n `52` status `ready` deltaP `1.451` edge `0.0968` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2382` n `52` status `ready` deltaP `13.4039` edge `0.0009` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.1864` n `52` status `ready` deltaP `9.1663` edge `0.0019` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5671` n `52` status `ready` deltaP `-4.1456` edge `0.0015` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.839` n `52` status `ready` deltaP `-0.9499` edge `0.0065` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.3082` n `52` status `ready` deltaP `-4.1511` edge `0.0002` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8525` n `52` status `ready` deltaP `-14.0373` edge `-0.0033` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
