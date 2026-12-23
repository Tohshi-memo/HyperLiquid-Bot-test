# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T18:22:32.719096+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10122`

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

- `market_context_high->metal_24h` score `-0.3207` n `108` status `ready` deltaP `5.7871` edge `0.0281` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.4551` n `123` status `ready` deltaP `1.026` edge `-0.002` maxDD `-0.421`
- `market_context_high->commodity_4h` score `-0.7782` n `118` status `ready` deltaP `4.4569` edge `-0.0135` maxDD `-1.6121`
- `market_context_high->metal_1h` score `-0.8087` n `123` status `ready` deltaP `-2.4378` edge `-0.0058` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-0.8423` n `118` status `ready` deltaP `3.2374` edge `0.0016` maxDD `-0.8265`
- `market_context_high->index_4h` score `-1.5505` n `118` status `ready` deltaP `-12.2675` edge `-0.0093` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.7781` n `123` status `ready` deltaP `-9.4993` edge `-0.01` maxDD `-0.9877`
- `market_context_high->commodity_1h` score `-1.839` n `123` status `ready` deltaP `-7.4035` edge `-0.0174` maxDD `-1.9192`
- `market_context_high->index_24h` score `-2.2794` n `108` status `ready` deltaP `-14.5834` edge `-0.0429` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.3253` n `118` status `ready` deltaP `-5.5239` edge `-0.023` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.2223` n `108` status `ready` deltaP `-2.6041` edge `-0.1147` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.9004` n `118` status `ready` deltaP `-17.3522` edge `-0.1263` maxDD `-12.646`
- `market_context_high->fx_24h` score `-3.9932` n `108` status `ready` deltaP `-3.125` edge `-0.0175` maxDD `-4.8882`
- `market_context_high->crypto_major_4h` score `-4.0323` n `118` status `ready` deltaP `0.3591` edge `-0.212` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-4.8081` n `123` status `ready` deltaP `-15.3814` edge `-0.1017` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.7283` n `123` status `ready` deltaP `-10.7821` edge `-0.1387` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.9337` n `123` status `ready` deltaP `-12.7075` edge `-0.1702` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.3752` n `118` status `ready` deltaP `-4.5422` edge `-0.2329` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-8.4873` n `108` status `ready` deltaP `-15.3935` edge `-0.4543` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-38.4814` n `108` status `ready` deltaP `-26.794` edge `-1.6197` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
