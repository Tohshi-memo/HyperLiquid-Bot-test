# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-13T06:37:32.614002+00:00`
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

- `market_context_high->unknown_24h` score `990.8718` n `33` status `ready` deltaP `2.2569` edge `82.5576` maxDD `0.0`
- `market_context_high->unknown_4h` score `185.0235` n `52` status `ready` deltaP `4.1745` edge `15.4013` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.451` n `33` status `ready` deltaP `39.0625` edge `2.1105` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `17.0929` n `33` status `ready` deltaP `37.5947` edge `1.1808` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `7.4388` n `33` status `ready` deltaP `14.9306` edge `0.767` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.2131` n `52` status `ready` deltaP `14.6224` edge `0.221` maxDD `-2.0577`
- `market_context_high->index_24h` score `2.9577` n `33` status `ready` deltaP `22.1118` edge `0.1378` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.606` n `52` status `ready` deltaP `10.0141` edge `0.4739` maxDD `-10.5245`
- `market_context_high->fx_24h` score `2.5484` n `33` status `ready` deltaP `31.3132` edge `0.0408` maxDD `-0.3081`
- `market_context_high->fx_4h` score `2.1698` n `52` status `ready` deltaP `28.4826` edge `0.0221` maxDD `-0.1598`
- `market_context_high->metal_4h` score `2.1662` n `52` status `ready` deltaP `21.0952` edge `0.0605` maxDD `-0.3158`
- `market_context_high->metal_24h` score `1.7648` n `33` status `ready` deltaP `12.6263` edge `0.1891` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.8605` n `53` status `ready` deltaP `8.6403` edge `0.0567` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3059` n `53` status `ready` deltaP `1.1242` edge `0.0996` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.3034` n `53` status `ready` deltaP `14.5379` edge `0.0017` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.1738` n `53` status `ready` deltaP `8.9397` edge `0.0018` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.6443` n `53` status `ready` deltaP `-5.6152` edge `0.0014` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.9122` n `52` status `ready` deltaP `-1.8645` edge `0.0065` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.303` n `52` status `ready` deltaP `-3.8462` edge `-0.0014` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8484` n `53` status `ready` deltaP `-14.0012` edge `-0.0032` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
