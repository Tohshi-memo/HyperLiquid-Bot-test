# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T16:37:40.097025+00:00`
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

- `market_context_high->fx_1h` score `-0.3392` n `118` status `ready` deltaP `2.2455` edge `-0.0013` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.3792` n `108` status `ready` deltaP `5.7871` edge `0.0206` maxDD `-3.6233`
- `market_context_high->commodity_4h` score `-0.7377` n `116` status `ready` deltaP `4.6152` edge `-0.0136` maxDD `-1.2732`
- `market_context_high->fx_4h` score `-0.7932` n `116` status `ready` deltaP `4.0054` edge `0.0019` maxDD `-0.7573`
- `market_context_high->commodity_1h` score `-0.9285` n `118` status `ready` deltaP `-6.1301` edge `-0.0162` maxDD `-1.6241`
- `market_context_high->metal_1h` score `-1.3493` n `118` status `ready` deltaP `-3.2427` edge `-0.0092` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.6271` n `116` status `ready` deltaP `-13.2464` edge `-0.0126` maxDD `-0.9491`
- `market_context_high->index_1h` score `-2.0021` n `118` status `ready` deltaP `-12.0141` edge `-0.0119` maxDD `-0.9877`
- `market_context_high->index_24h` score `-2.3254` n `108` status `ready` deltaP `-14.5834` edge `-0.0488` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.4855` n `116` status `ready` deltaP `-6.5969` edge `-0.0292` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.4959` n `108` status `ready` deltaP `-3.8194` edge `-0.1294` maxDD `-5.2506`
- `market_context_high->fx_24h` score `-3.9836` n `108` status `ready` deltaP `-3.125` edge `-0.0167` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.1938` n `116` status `ready` deltaP `-18.4188` edge `-0.1568` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-4.2882` n `116` status `ready` deltaP `-0.8726` edge `-0.2366` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1394` n `118` status `ready` deltaP `-17.1521` edge `-0.1175` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-6.054` n `118` status `ready` deltaP `-12.8133` edge `-0.1523` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.3081` n `118` status `ready` deltaP `-14.658` edge `-0.1884` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.625` n `116` status `ready` deltaP `-5.2249` edge `-0.2492` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-8.9717` n `108` status `ready` deltaP `-15.3935` edge `-0.5164` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-39.0514` n `108` status `ready` deltaP `-26.794` edge `-1.6672` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
