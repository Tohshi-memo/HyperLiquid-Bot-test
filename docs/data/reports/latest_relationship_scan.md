# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T19:37:32.732759+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10189`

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

- `market_context_high->metal_24h` score `-0.2645` n `108` status `ready` deltaP `5.7871` edge `0.0353` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3513` n `128` status `ready` deltaP `2.2782` edge `-0.0017` maxDD `-0.421`
- `market_context_high->metal_1h` score `-0.7369` n `128` status `ready` deltaP `-1.2818` edge `-0.0043` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7569` n `118` status `ready` deltaP `4.7618` edge `-0.0128` maxDD `-1.6121`
- `market_context_high->fx_4h` score `-0.8098` n `118` status `ready` deltaP `3.8471` edge `0.0017` maxDD `-0.8265`
- `market_context_high->index_4h` score `-1.5442` n `118` status `ready` deltaP `-12.2675` edge `-0.0085` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.5722` n `128` status `ready` deltaP `-7.1809` edge `-0.0083` maxDD `-0.9877`
- `market_context_high->commodity_1h` score `-2.1393` n `128` status `ready` deltaP `-7.9107` edge `-0.0185` maxDD `-2.2299`
- `market_context_high->index_24h` score `-2.2451` n `108` status `ready` deltaP `-14.5834` edge `-0.0385` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.3181` n `118` status `ready` deltaP `-5.5239` edge `-0.0224` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.0329` n `108` status `ready` deltaP `-1.7361` edge `-0.1047` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.8544` n `118` status `ready` deltaP `-17.3522` edge `-0.1204` maxDD `-12.646`
- `market_context_high->fx_24h` score `-4.0004` n `108` status `ready` deltaP `-3.125` edge `-0.0181` maxDD `-4.8882`
- `market_context_high->crypto_major_4h` score `-4.0354` n `118` status `ready` deltaP `0.3591` edge `-0.2124` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-4.3918` n `128` status `ready` deltaP `-12.9678` edge `-0.0831` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.3595` n `128` status `ready` deltaP `-9.127` edge `-0.119` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.4409` n `128` status `ready` deltaP `-10.3574` edge `-0.1448` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.362` n `118` status `ready` deltaP `-4.5422` edge `-0.2318` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-8.1457` n `108` status `ready` deltaP `-15.3935` edge `-0.4105` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-38.017` n `108` status `ready` deltaP `-26.794` edge `-1.581` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
