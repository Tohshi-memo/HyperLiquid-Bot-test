# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T20:52:34.391811+00:00`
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

- `market_context_high->fx_1h` score `-0.2224` n `133` status `ready` deltaP `3.8292` edge `-0.0013` maxDD `-0.421`
- `market_context_high->metal_24h` score `-0.2271` n `108` status `ready` deltaP `5.7871` edge `0.0401` maxDD `-3.6233`
- `market_context_high->metal_1h` score `-0.6203` n `133` status `ready` deltaP `0.5392` edge `-0.0015` maxDD `-1.1966`
- `market_context_high->commodity_4h` score `-0.7177` n `121` status `ready` deltaP `5.3958` edge `-0.0119` maxDD `-1.6201`
- `market_context_high->fx_4h` score `-0.8394` n `121` status `ready` deltaP `3.2856` edge `0.0018` maxDD `-0.8389`
- `market_context_high->index_1h` score `-1.3839` n `133` status `ready` deltaP `-5.0369` edge `-0.0069` maxDD `-0.9877`
- `market_context_high->commodity_1h` score `-1.9044` n `133` status `ready` deltaP `-5.6492` edge `-0.014` maxDD `-2.2299`
- `market_context_high->metal_4h` score `-2.133` n `121` status `ready` deltaP `-4.2002` edge `-0.0158` maxDD `-2.3824`
- `market_context_high->index_24h` score `-2.2225` n `108` status `ready` deltaP `-14.5834` edge `-0.0356` maxDD `-1.5022`
- `market_context_high->index_4h` score `-2.2343` n `121` status `ready` deltaP `-10.8597` edge `-0.0061` maxDD `-0.9491`
- `market_context_high->commodity_24h` score `-2.853` n `108` status `ready` deltaP `-0.868` edge `-0.0955` maxDD `-5.2506`
- `market_context_high->equity_4h` score `-3.5742` n `121` status `ready` deltaP `-15.8184` edge `-0.0947` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-3.809` n `121` status `ready` deltaP `1.4727` edge `-0.1908` maxDD `-17.9215`
- `market_context_high->fx_24h` score `-4.0064` n `108` status `ready` deltaP `-3.125` edge `-0.0186` maxDD `-4.8882`
- `market_context_high->equity_1h` score `-4.0561` n `133` status `ready` deltaP `-10.7357` edge `-0.07` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.1737` n `133` status `ready` deltaP `-7.8846` edge `-0.1118` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-6.2926` n `133` status `ready` deltaP `-9.3884` edge `-0.1389` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.0024` n `121` status `ready` deltaP `-3.1975` edge `-0.2108` maxDD `-22.1134`
- `market_context_high->equity_24h` score `-7.9078` n `108` status `ready` deltaP `-15.3935` edge `-0.38` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-37.5615` n `108` status `ready` deltaP `-26.6204` edge `-1.5442` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
