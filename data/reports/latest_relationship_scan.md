# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-17T19:52:28.040555+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9121`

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

- `market_context_high->unknown_24h` score `964.3206` n `33` status `ready` deltaP `3.4722` edge `80.3369` maxDD `0.0`
- `news_risk_high->unknown_4h` score `883.3506` n `39` status `ready` deltaP `5.8748` edge `73.5806` maxDD `-0.2439`
- `news_risk_high->unknown_24h` score `661.8387` n `39` status `ready` deltaP `-4.2201` edge `55.1911` maxDD `-0.1125`
- `market_context_high->unknown_4h` score `230.5935` n `38` status `ready` deltaP `-2.2224` edge `19.2804` maxDD `-1.9569`
- `market_context_high->unknown_1h` score `191.4453` n `38` status `ready` deltaP `5.468` edge `15.9365` maxDD `-0.5344`
- `market_context_high->crypto_alt_24h` score `12.5798` n `33` status `ready` deltaP `22.7273` edge `0.9628` maxDD `-2.2802`
- `market_context_high->crypto_major_24h` score `9.3025` n `33` status `ready` deltaP `20.8176` edge `0.7147` maxDD `-4.5951`
- `market_context_high->equity_24h` score `4.6139` n `33` status `ready` deltaP `19.9179` edge `0.3369` maxDD `-5.1486`
- `market_context_high->commodity_24h` score `3.3327` n `33` status `ready` deltaP `34.8485` edge `0.23` maxDD `-2.1381`
- `market_context_high->metal_24h` score `3.2238` n `33` status `ready` deltaP `23.6585` edge `0.1527` maxDD `-1.6753`
- `market_context_high->index_24h` score `2.6982` n `33` status `ready` deltaP `28.6932` edge `0.0581` maxDD `-0.2963`
- `market_context_high->crypto_alt_1h` score `2.2744` n `38` status `ready` deltaP `25.6303` edge `0.0417` maxDD `-0.8425`
- `news_risk_high->commodity_24h` score `2.1056` n `39` status `ready` deltaP `26.9231` edge `0.1167` maxDD `-0.4321`
- `market_context_high->commodity_1h` score `1.305` n `38` status `ready` deltaP `15.7028` edge `0.0265` maxDD `-0.4615`
- `news_risk_high->fx_4h` score `1.0475` n `39` status `ready` deltaP `17.4015` edge `0.0059` maxDD `-0.1029`
- `market_context_high->commodity_4h` score `0.8688` n `38` status `ready` deltaP `11.2484` edge `0.0767` maxDD `-0.8915`
- `news_risk_high->metal_4h` score `0.8376` n `39` status `ready` deltaP `15.6973` edge `-0.0007` maxDD `-0.0649`
- `news_risk_high->commodity_4h` score `0.42` n `39` status `ready` deltaP `9.764` edge `0.0219` maxDD `-0.3182`
- `news_risk_high->metal_1h` score `0.1619` n `39` status `ready` deltaP `7.0283` edge `-0.0004` maxDD `-0.056`
- `market_context_high->fx_4h` score `-0.0792` n `38` status `ready` deltaP `6.0654` edge `-0.0037` maxDD `-0.4183`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
