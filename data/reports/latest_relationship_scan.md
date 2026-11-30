# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-11-30T09:22:28.581718+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8708`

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

- `market_context_high->equity_24h` score `5.3168` n `74` status `ready` deltaP `17.4644` edge `0.3463` maxDD `-0.2397`
- `market_context_high->commodity_24h` score `2.5787` n `74` status `ready` deltaP `30.2083` edge `0.0135` maxDD `0.0`
- `market_context_high->index_24h` score `1.0748` n `74` status `ready` deltaP `14.8602` edge `0.0432` maxDD `-0.2158`
- `market_context_high->fx_1h` score `0.2932` n `92` status `ready` deltaP `9.2163` edge `0.0002` maxDD `-0.2578`
- `market_context_high->fx_24h` score `-0.073` n `74` status `ready` deltaP `7.9721` edge `-0.0079` maxDD `-1.0354`
- `market_context_high->commodity_1h` score `-0.4112` n `92` status `ready` deltaP `-2.0958` edge `0.0075` maxDD `-0.366`
- `market_context_high->metal_1h` score `-0.5714` n `92` status `ready` deltaP `-1.126` edge `-0.0075` maxDD `-0.6603`
- `market_context_high->index_1h` score `-0.6495` n `92` status `ready` deltaP `-3.9703` edge `-0.0056` maxDD `-0.4295`
- `market_context_high->metal_4h` score `-0.8909` n `92` status `ready` deltaP `-4.5002` edge `-0.0106` maxDD `-0.5561`
- `market_context_high->fx_4h` score `-0.9335` n `92` status `ready` deltaP `-0.6893` edge `-0.0064` maxDD `-1.3434`
- `market_context_high->metal_24h` score `-0.9731` n `74` status `ready` deltaP `3.8523` edge `-0.0457` maxDD `-1.3792`
- `market_context_high->commodity_4h` score `-1.512` n `92` status `ready` deltaP `-15.065` edge `0.0411` maxDD `-1.0946`
- `market_context_high->index_4h` score `-1.9612` n `92` status `ready` deltaP `-10.79` edge `-0.0047` maxDD `-0.984`
- `market_context_high->equity_4h` score `-2.0019` n `92` status `ready` deltaP `-4.6329` edge `-0.0221` maxDD `-6.9605`
- `market_context_high->equity_1h` score `-2.0173` n `92` status `ready` deltaP `-3.7425` edge `-0.0501` maxDD `-3.7783`
- `market_context_high->crypto_major_1h` score `-2.3205` n `92` status `ready` deltaP `-8.6957` edge `-0.0407` maxDD `-13.2394`
- `market_context_high->crypto_major_4h` score `-3.0237` n `92` status `ready` deltaP `2.0347` edge `0.0759` maxDD `-24.836`
- `market_context_high->crypto_alt_1h` score `-5.5675` n `92` status `ready` deltaP `-13.3494` edge `-0.1186` maxDD `-16.8423`
- `market_context_high->crypto_alt_4h` score `-9.2001` n `92` status `ready` deltaP `-13.6003` edge `-0.2895` maxDD `-52.6129`
- `market_context_high->crypto_major_24h` score `-10.8771` n `74` status `ready` deltaP `-22.4522` edge `-0.2275` maxDD `-63.3858`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
