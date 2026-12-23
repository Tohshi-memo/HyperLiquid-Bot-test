# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T05:37:38.547596+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10084`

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

- `market_context_high->metal_24h` score `-0.1989` n `109` status `ready` deltaP `7.8746` edge `0.0304` maxDD `-2.9576`
- `market_context_high->fx_1h` score `-0.4398` n `123` status `ready` deltaP `1.5396` edge `-0.0024` maxDD `-0.5612`
- `market_context_high->commodity_1h` score `-0.7475` n `123` status `ready` deltaP `-4.7709` edge `-0.0085` maxDD `-1.1093`
- `market_context_high->commodity_4h` score `-0.8696` n `122` status `ready` deltaP `2.499` edge `-0.0175` maxDD `-1.1846`
- `market_context_high->metal_1h` score `-1.1993` n `123` status `ready` deltaP `-1.968` edge `-0.0052` maxDD `-1.1966`
- `market_context_high->fx_4h` score `-1.2759` n `122` status `ready` deltaP `3.4311` edge `0.0007` maxDD `-0.7255`
- `market_context_high->index_4h` score `-1.5464` n `122` status `ready` deltaP `-11.8353` edge `-0.012` maxDD `-0.9212`
- `market_context_high->index_1h` score `-1.9073` n `123` status `ready` deltaP `-11.5744` edge `-0.0112` maxDD `-0.9799`
- `market_context_high->metal_4h` score `-2.2176` n `122` status `ready` deltaP `-3.7935` edge `-0.0199` maxDD `-2.8358`
- `market_context_high->commodity_24h` score `-2.9361` n `109` status `ready` deltaP `-4.1571` edge `-0.1171` maxDD `-2.3222`
- `market_context_high->crypto_alt_1h` score `-3.355` n `123` status `ready` deltaP `-8.7508` edge `-0.1242` maxDD `-13.8071`
- `market_context_high->index_24h` score `-3.6394` n `109` status `ready` deltaP `-15.1153` edge `-0.0504` maxDD `-1.5022`
- `market_context_high->equity_4h` score `-3.8459` n `122` status `ready` deltaP `-14.924` edge `-0.1365` maxDD `-12.566`
- `market_context_high->fx_24h` score `-4.0055` n `109` status `ready` deltaP `-2.5883` edge `-0.014` maxDD `-5.5361`
- `market_context_high->equity_1h` score `-5.0565` n `123` status `ready` deltaP `-17.7559` edge `-0.1076` maxDD `-10.2987`
- `market_context_high->crypto_major_1h` score `-6.4443` n `123` status `ready` deltaP `-11.4247` edge `-0.1519` maxDD `-15.7166`
- `market_context_high->crypto_major_4h` score `-7.2206` n `122` status `ready` deltaP `-1.1046` edge `-0.2525` maxDD `-20.6814`
- `market_context_high->crypto_alt_4h` score `-7.2314` n `122` status `ready` deltaP `-3.6985` edge `-0.23` maxDD `-21.8365`
- `market_context_high->equity_24h` score `-14.9618` n `109` status `ready` deltaP `-19.1323` edge `-0.5845` maxDD `-23.4483`
- `market_context_high->crypto_major_24h` score `-24.583` n `109` status `ready` deltaP `-26.072` edge `-1.5694` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
