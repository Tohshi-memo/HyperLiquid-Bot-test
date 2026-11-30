# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T07:07:28.447275+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8936`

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

- `market_context_high->commodity_24h` score `2.8345` n `65` status `ready` deltaP `31.7708` edge `0.0244` maxDD `0.0`
- `market_context_high->equity_24h` score `2.2428` n `65` status `ready` deltaP `15.2191` edge `0.1051` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1065` n `65` status `ready` deltaP `15.8307` edge `0.0084` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.4476` n `65` status `ready` deltaP `12.6149` edge `0.0059` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.294` n `92` status `ready` deltaP `9.2163` edge `0.0003` maxDD `-0.2578`
- `market_context_high->commodity_1h` score `-0.4104` n `92` status `ready` deltaP `-2.0958` edge `0.0076` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.6143` n `92` status `ready` deltaP `-1.8745` edge `-0.008` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.669` n `92` status `ready` deltaP `-4.2697` edge `-0.0061` maxDD `-0.4295`
- `market_context_high->fx_4h` score `-0.9251` n `92` status `ready` deltaP `-0.6893` edge `-0.0057` maxDD `-1.3434`
- `market_context_high->metal_4h` score `-0.9256` n `92` status `ready` deltaP `-4.9576` edge `-0.012` maxDD `-0.5561`
- `market_context_high->metal_24h` score `-1.0357` n `65` status `ready` deltaP `2.289` edge `-0.0433` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.4799` n `92` status `ready` deltaP `-14.9125` edge `0.0442` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9217` n `92` status `ready` deltaP `-10.1802` edge `-0.0037` maxDD `-0.984`
- `market_context_high->equity_4h` score `-1.9453` n `92` status `ready` deltaP `-4.0231` edge `-0.0189` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.178` n `92` status `ready` deltaP `-4.7904` edge `-0.0565` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3953` n `92` status `ready` deltaP `-9.4442` edge `-0.0453` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.1603` n `92` status `ready` deltaP `0.9676` edge `0.0655` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.613` n `92` status `ready` deltaP `-13.6488` edge `-0.1204` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.2427` n `92` status `ready` deltaP `-14.21` edge `-0.2909` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-21.0295` n `65` status `ready` deltaP `-31.3408` edge `-0.5262` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
