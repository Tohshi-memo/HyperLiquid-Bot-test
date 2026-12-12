# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-12T22:07:39.905611+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `120`

- Symbol pattern count: `9827`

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

- `market_context_high->unknown_24h` score `936.7602` n `33` status `ready` deltaP `2.2569` edge `78.0483` maxDD `0.0`
- `market_context_high->unknown_4h` score `173.949` n `52` status `ready` deltaP `4.4793` edge `14.4764` maxDD `-0.5073`
- `market_context_high->equity_24h` score `28.3701` n `33` status `ready` deltaP `40.4514` edge `2.0945` maxDD `0.0`
- `market_context_high->crypto_alt_24h` score `13.8485` n `33` status `ready` deltaP `34.9905` edge `0.9278` maxDD `-0.2287`
- `market_context_high->crypto_major_24h` score `4.1177` n `33` status `ready` deltaP `14.757` edge `0.4914` maxDD `-16.7312`
- `market_context_high->crypto_alt_4h` score `3.2105` n `52` status `ready` deltaP `15.3846` edge `0.2157` maxDD `-2.0577`
- `market_context_high->fx_24h` score `3.0632` n `33` status `ready` deltaP `37.0423` edge `0.0455` maxDD `-0.3081`
- `market_context_high->index_24h` score `2.6375` n `33` status `ready` deltaP `18.8132` edge `0.1331` maxDD `-0.432`
- `market_context_high->crypto_major_4h` score `2.3512` n `52` status `ready` deltaP `9.4044` edge `0.4453` maxDD `-10.5245`
- `market_context_high->fx_4h` score `2.0931` n `52` status `ready` deltaP `27.568` edge `0.0218` maxDD `-0.1598`
- `market_context_high->metal_4h` score `2.0517` n `52` status `ready` deltaP `19.7232` edge `0.0601` maxDD `-0.3158`
- `market_context_high->metal_24h` score `1.6898` n `33` status `ready` deltaP `12.2791` edge `0.1818` maxDD `-1.0949`
- `market_context_high->crypto_alt_1h` score `0.8686` n `52` status `ready` deltaP `8.1414` edge `0.0607` maxDD `-2.0741`
- `market_context_high->crypto_major_1h` score `0.3292` n `52` status `ready` deltaP `1.6007` edge `0.0994` maxDD `-2.4297`
- `market_context_high->commodity_1h` score `0.2374` n `52` status `ready` deltaP `13.4039` edge `0.0008` maxDD `-1.4446`
- `market_context_high->fx_1h` score `0.2027` n `52` status `ready` deltaP `9.4657` edge `0.002` maxDD `-0.1294`
- `market_context_high->metal_1h` score `-0.5585` n `52` status `ready` deltaP `-3.9959` edge `0.0016` maxDD `-1.0585`
- `market_context_high->index_4h` score `-0.8062` n `52` status `ready` deltaP `-0.645` edge `0.0072` maxDD `-0.2734`
- `market_context_high->equity_4h` score `-1.3274` n `52` status `ready` deltaP `-4.1511` edge `-0.0014` maxDD `-1.8569`
- `market_context_high->index_1h` score `-1.8093` n `52` status `ready` deltaP `-13.5882` edge `-0.0027` maxDD `-0.2659`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
