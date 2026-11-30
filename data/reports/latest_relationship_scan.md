# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T02:52:31.446551+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8944`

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

- `market_context_high->commodity_24h` score `3.5554` n `65` status `ready` deltaP `34.7222` edge `0.0648` maxDD `0.0`
- `market_context_high->equity_24h` score `1.29` n `65` status `ready` deltaP `15.2191` edge `0.0257` maxDD `-0.2397`
- `market_context_high->fx_24h` score `1.1641` n `65` status `ready` deltaP `15.8307` edge `0.0132` maxDD `-0.0718`
- `market_context_high->index_24h` score `0.3132` n `65` status `ready` deltaP `12.6149` edge `-0.0053` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2426` n `92` status `ready` deltaP `8.3181` edge `-0.0003` maxDD `-0.2578`
- `market_context_high->fx_4h` score `0.0078` n `80` status `ready` deltaP `5.0915` edge `0.0063` maxDD `-0.1673`
- `market_context_high->commodity_1h` score `-0.3356` n `92` status `ready` deltaP `-1.0479` edge `0.0102` maxDD `-0.366`
- `market_context_high->index_1h` score `-0.5989` n `92` status `ready` deltaP `-3.0721` edge `-0.0051` maxDD `-0.4295`
- `market_context_high->metal_1h` score `-0.6345` n `92` status `ready` deltaP `-2.0242` edge `-0.0096` maxDD `-0.6603`
- `market_context_high->metal_24h` score `-0.9354` n `65` status `ready` deltaP `3.6779` edge `-0.0397` maxDD `-1.3792`
- `market_context_high->metal_4h` score `-1.2434` n `80` status `ready` deltaP `-2.7744` edge `-0.0115` maxDD `-0.5561`
- `market_context_high->commodity_4h` score `-2.052` n `80` status `ready` deltaP `-22.1037` edge `0.0188` maxDD `-1.0946`
- `market_context_high->equity_1h` score `-2.1012` n `92` status `ready` deltaP `-4.3413` edge `-0.0531` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.393` n `92` status `ready` deltaP `-9.2945` edge `-0.046` maxDD `-13.2394`
- `market_context_high->index_4h` score `-2.4308` n `80` status `ready` deltaP `-18.2012` edge `-0.0155` maxDD `-0.984`
- `market_context_high->equity_4h` score `-3.037` n `80` status `ready` deltaP `-12.0122` edge `-0.1056` maxDD `-6.9605`
- `market_context_high->crypto_major_4h` score `-4.7254` n `80` status `ready` deltaP `-6.5854` edge `-0.0848` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.7006` n `92` status `ready` deltaP `-14.0979` edge `-0.1247` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-16.7907` n `80` status `ready` deltaP `-24.3293` edge `-0.4377` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-20.2262` n `65` status `ready` deltaP `-30.2991` edge `-0.4662` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
