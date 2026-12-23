# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T17:23:00.413400+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10102`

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

- `market_context_high->metal_24h` score `-0.3511` n `108` status `ready` deltaP `5.7871` edge `0.0242` maxDD `-3.6233`
- `market_context_high->fx_1h` score `-0.3752` n `119` status `ready` deltaP `1.8253` edge `-0.0015` maxDD `-0.3548`
- `market_context_high->commodity_4h` score `-0.7038` n `116` status `ready` deltaP `5.0725` edge `-0.0123` maxDD `-1.2732`
- `market_context_high->fx_4h` score `-0.7932` n `116` status `ready` deltaP `4.0054` edge `0.0019` maxDD `-0.7573`
- `market_context_high->commodity_1h` score `-0.9897` n `119` status `ready` deltaP `-6.6359` edge `-0.0164` maxDD `-1.6332`
- `market_context_high->metal_1h` score `-1.3115` n `119` status `ready` deltaP `-2.9651` edge `-0.0079` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.6186` n `116` status `ready` deltaP `-13.2464` edge `-0.0115` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9545` n `119` status `ready` deltaP `-11.4942` edge `-0.0114` maxDD `-0.9877`
- `market_context_high->index_24h` score `-2.3044` n `108` status `ready` deltaP `-14.5834` edge `-0.0461` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.4625` n `116` status `ready` deltaP `-6.4444` edge `-0.0283` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.3859` n `108` status `ready` deltaP `-3.2986` edge `-0.1237` maxDD `-5.2506`
- `market_context_high->fx_24h` score `-3.9896` n `108` status `ready` deltaP `-3.125` edge `-0.0172` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.1337` n `116` status `ready` deltaP `-18.4188` edge `-0.1491` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-4.1927` n `116` status `ready` deltaP `-0.4153` edge `-0.2274` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.0667` n `119` status `ready` deltaP `-16.618` edge `-0.115` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-6.0141` n `119` status `ready` deltaP `-12.4503` edge `-0.1514` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.2443` n `119` status `ready` deltaP `-14.2807` edge `-0.1856` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.5212` n `116` status `ready` deltaP `-4.7676` edge `-0.2436` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-8.7541` n `108` status `ready` deltaP `-15.3935` edge `-0.4885` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-38.8174` n `108` status `ready` deltaP `-26.794` edge `-1.6477` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
