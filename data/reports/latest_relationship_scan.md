# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T16:22:40.325993+00:00`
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

- `market_context_high->fx_1h` score `-0.326` n `118` status `ready` deltaP `2.3952` edge `-0.0012` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.4244` n `107` status `ready` deltaP `5.2765` edge `0.0182` maxDD `-3.6233`
- `market_context_high->commodity_4h` score `-0.748` n `116` status `ready` deltaP `4.4627` edge `-0.0139` maxDD `-1.2732`
- `market_context_high->fx_4h` score `-0.7845` n `116` status `ready` deltaP `4.1579` edge `0.002` maxDD `-0.7573`
- `market_context_high->commodity_1h` score `-0.9277` n `118` status `ready` deltaP `-6.1301` edge `-0.0161` maxDD `-1.6241`
- `market_context_high->metal_1h` score `-1.3325` n `118` status `ready` deltaP `-3.093` edge `-0.0088` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.6295` n `116` status `ready` deltaP `-13.2464` edge `-0.0129` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9889` n `118` status `ready` deltaP `-11.8644` edge `-0.0118` maxDD `-0.9877`
- `market_context_high->index_24h` score `-2.3657` n `107` status `ready` deltaP `-15.1026` edge `-0.0505` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.4879` n `116` status `ready` deltaP `-6.5969` edge `-0.0294` maxDD `-2.3824`
- `market_context_high->commodity_24h` score `-3.2929` n `107` status `ready` deltaP `-3.4738` edge `-0.1244` maxDD `-4.4814`
- `market_context_high->fx_24h` score `-3.9518` n `107` status `ready` deltaP `-2.7875` edge `-0.0163` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.2039` n `116` status `ready` deltaP `-18.4188` edge `-0.1581` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-4.3164` n `116` status `ready` deltaP `-1.0251` edge `-0.2392` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.1046` n `118` status `ready` deltaP `-17.0024` edge `-0.1156` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-6.024` n `118` status `ready` deltaP `-12.6636` edge `-0.1508` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.271` n `118` status `ready` deltaP `-14.5083` edge `-0.1863` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.6552` n `116` status `ready` deltaP `-5.3774` edge `-0.2507` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.1429` n `107` status `ready` deltaP `-15.956` edge `-0.5346` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-39.5278` n `107` status `ready` deltaP `-27.5296` edge `-1.702` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
