# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T07:52:29.176663+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `8680`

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

- `market_context_high->unknown_24h` score `1014.3474` n `33` status `ready` deltaP `2.2569` edge `84.5139` maxDD `0.0`
- `market_context_high->unknown_4h` score `186.9255` n `52` status `ready` deltaP `4.1745` edge `15.5598` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.3584` n `33` status `ready` deltaP `38.7153` edge `2.1051` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `17.5717` n `33` status `ready` deltaP `37.5947` edge `1.2207` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `7.9548` n `33` status `ready` deltaP `14.9306` edge `0.81` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.3463` n `52` status `ready` deltaP `14.6224` edge `0.2321` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9577` n `33` status `ready` deltaP `22.1118` edge `0.1378` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.6661` n `52` status `ready` deltaP `10.0141` edge `0.4816` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.4682` n `33` status `ready` deltaP `30.4451` edge `0.0399` maxDD `-0.3081`
- `market_context_high->metal_4h` score `2.182` n `52` status `ready` deltaP `21.2476` edge `0.0608` maxDD `-0.3158`
- `market_context_high->fx_4h` score `2.1808` n `52` status `ready` deltaP `28.6351` edge `0.022` maxDD `-0.1598`
- `market_context_high->metal_24h` score `1.7664` n `33` status `ready` deltaP `12.6263` edge `0.1893` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.9747` n `57` status `ready` deltaP `10.0982` edge `0.0565` maxDD `-2.0741`
- `market_context_high->commodity_1h` score `0.4333` n `57` status `ready` deltaP `14.0745` edge `0.002` maxDD `-1.4446`
- `market_context_high->crypto_major_1h` score `0.3651` n `57` status `ready` deltaP `2.6973` edge `0.0967` maxDD `-2.4297`
- `market_context_high->fx_1h` score `-0.0179` n `57` status `ready` deltaP `5.2842` edge `0.0016` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.8543` n `57` status `ready` deltaP `-8.3438` edge `0.001` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.9134` n `52` status `ready` deltaP `-1.8645` edge `0.0064` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.2922` n `52` status `ready` deltaP `-3.8462` edge `-0.0005` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.6058` n `57` status `ready` deltaP `-11.1041` edge `-0.0023` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
