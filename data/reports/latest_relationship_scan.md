# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T16:07:34.735916+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `96`

- Symbol pattern count: `10096`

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

- `market_context_high->fx_1h` score `-0.314` n `118` status `ready` deltaP `2.5449` edge `-0.0012` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.4671` n `106` status `ready` deltaP `4.7563` edge `0.0162` maxDD `-3.6233`
- `market_context_high->commodity_4h` score `-0.7598` n `116` status `ready` deltaP `4.3103` edge `-0.0144` maxDD `-1.2732`
- `market_context_high->fx_4h` score `-0.7837` n `116` status `ready` deltaP `4.1579` edge `0.0021` maxDD `-0.7573`
- `market_context_high->commodity_1h` score `-0.9277` n `118` status `ready` deltaP `-6.1301` edge `-0.0161` maxDD `-1.6241`
- `market_context_high->metal_1h` score `-1.3158` n `118` status `ready` deltaP `-2.9433` edge `-0.0084` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.631` n `116` status `ready` deltaP `-13.2464` edge `-0.0131` maxDD `-0.9491`
- `market_context_high->index_1h` score `-1.9745` n `118` status `ready` deltaP `-11.7147` edge `-0.0116` maxDD `-0.9877`
- `market_context_high->commodity_24h` score `-2.0033` n `106` status `ready` deltaP `-3.1184` edge `-0.1191` maxDD `-3.6893`
- `market_context_high->index_24h` score `-2.4072` n `106` status `ready` deltaP `-15.6316` edge `-0.0523` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.5049` n `116` status `ready` deltaP `-6.7493` edge `-0.0298` maxDD `-2.3824`
- `market_context_high->fx_24h` score `-3.9219` n `106` status `ready` deltaP `-2.4436` edge `-0.0161` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.2102` n `116` status `ready` deltaP `-18.4188` edge `-0.1589` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-4.3446` n `116` status `ready` deltaP `-1.1775` edge `-0.2418` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.0662` n `118` status `ready` deltaP `-16.8527` edge `-0.1134` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.9928` n `118` status `ready` deltaP `-12.5139` edge `-0.1492` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.2338` n `118` status `ready` deltaP `-14.3586` edge `-0.1842` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.6806` n `116` status `ready` deltaP `-5.5298` edge `-0.2518` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.3006` n `106` status `ready` deltaP `-16.5291` edge `-0.551` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-40.0114` n `106` status `ready` deltaP `-28.279` edge `-1.7373` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
