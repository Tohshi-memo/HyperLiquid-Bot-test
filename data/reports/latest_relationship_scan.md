# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T08:52:27.553087+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `104`

- Symbol pattern count: `9568`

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

- `market_context_high->unknown_24h` score `1034.625` n `33` status `ready` deltaP `2.2569` edge `86.2037` maxDD `0.0`
- `market_context_high->unknown_4h` score `186.5859` n `52` status `ready` deltaP `4.1745` edge `15.5315` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.2905` n `33` status `ready` deltaP `38.5417` edge `2.1006` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `17.9257` n `33` status `ready` deltaP `37.5947` edge `1.2502` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `8.3016` n `33` status `ready` deltaP `14.9306` edge `0.8389` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.4555` n `52` status `ready` deltaP `14.6224` edge `0.2412` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9589` n `33` status `ready` deltaP `22.1118` edge `0.1379` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.6988` n `52` status `ready` deltaP `10.0141` edge `0.4858` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.4042` n `33` status `ready` deltaP `29.7507` edge `0.0392` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.1832` n `52` status `ready` deltaP `21.2476` edge `0.0609` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.1784` n `52` status `ready` deltaP `28.6351` edge `0.0218` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7679` n `33` status `ready` deltaP `12.6263` edge `0.1895` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `1.0586` n `57` status `ready` deltaP `10.697` edge `0.0595` maxDD `-2.0741`
- `market_context_high->commodity_1h` score `0.4572` n `57` status `ready` deltaP `14.3739` edge `0.002` maxDD `-1.4446`
- `market_context_high->crypto_major_1h` score `0.3675` n `57` status `ready` deltaP `2.6973` edge `0.097` maxDD `-2.4297`
- `market_context_high->fx_1h` score `-0.0023` n `57` status `ready` deltaP `5.5836` edge `0.0016` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.8543` n `57` status `ready` deltaP `-8.3438` edge `0.001` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.9134` n `52` status `ready` deltaP `-1.8645` edge `0.0064` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.2934` n `52` status `ready` deltaP `-3.8462` edge `-0.0006` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.6549` n `57` status `ready` deltaP `-11.7029` edge `-0.0024` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
