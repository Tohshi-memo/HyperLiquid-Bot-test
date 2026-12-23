# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T16:52:40.457036+00:00`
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

- `market_context_high->fx_1h` score `-0.3524` n `118` status `ready` deltaP `2.0958` edge `-0.0014` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.369` n `108` status `ready` deltaP `5.7871` edge `0.0219` maxDD `-3.6233`
- `market_context_high->commodity_4h` score `-0.7267` n `116` status `ready` deltaP `4.7676` edge `-0.0132` maxDD `-1.2732`
- `market_context_high->fx_4h` score `-0.7932` n `116` status `ready` deltaP `4.0054` edge `0.0019` maxDD `-0.7573`
- `market_context_high->commodity_1h` score `-0.9386` n `118` status `ready` deltaP `-6.2798` edge `-0.0165` maxDD `-1.6241`
- `market_context_high->metal_1h` score `-1.3637` n `118` status `ready` deltaP `-3.3924` edge `-0.0094` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.6248` n `116` status `ready` deltaP `-13.2464` edge `-0.0123` maxDD `-0.9491`
- `market_context_high->index_1h` score `-2.0009` n `118` status `ready` deltaP `-12.0141` edge `-0.0118` maxDD `-0.9877`
- `market_context_high->index_24h` score `-2.3184` n `108` status `ready` deltaP `-14.5834` edge `-0.0479` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.4697` n `116` status `ready` deltaP `-6.4444` edge `-0.0289` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.4605` n `108` status `ready` deltaP `-3.6458` edge `-0.1276` maxDD `-5.2506`
- `market_context_high->fx_24h` score `-3.986` n `108` status `ready` deltaP `-3.125` edge `-0.0169` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.1805` n `116` status `ready` deltaP `-18.4188` edge `-0.1551` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-4.2569` n `116` status `ready` deltaP `-0.7202` edge `-0.2336` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1406` n `118` status `ready` deltaP `-17.1521` edge `-0.1176` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-6.0732` n `118` status `ready` deltaP `-12.963` edge `-0.1529` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.3273` n `118` status `ready` deltaP `-14.8077` edge `-0.189` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.596` n `116` status `ready` deltaP `-5.0725` edge `-0.2478` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-8.9015` n `108` status `ready` deltaP `-15.3935` edge `-0.5074` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-38.9746` n `108` status `ready` deltaP `-26.794` edge `-1.6608` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
