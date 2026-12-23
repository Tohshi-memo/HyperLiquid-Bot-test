# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-23T15:52:50.130378+00:00`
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

- `market_context_high->fx_1h` score `-0.3009` n `118` status `ready` deltaP `2.6946` edge `-0.0011` maxDD `-0.3548`
- `market_context_high->metal_24h` score `-0.4508` n `105` status `ready` deltaP `5.005` edge `0.0156` maxDD `-3.5406`
- `market_context_high->commodity_4h` score `-0.7709` n `116` status `ready` deltaP `4.1579` edge `-0.0148` maxDD `-1.2732`
- `market_context_high->fx_4h` score `-0.7837` n `116` status `ready` deltaP `4.1579` edge `0.0021` maxDD `-0.7573`
- `market_context_high->commodity_1h` score `-0.9261` n `118` status `ready` deltaP `-6.1301` edge `-0.0159` maxDD `-1.6241`
- `market_context_high->metal_1h` score `-1.3134` n `118` status `ready` deltaP `-2.9433` edge `-0.0082` maxDD `-1.1966`
- `market_context_high->index_4h` score `-1.6405` n `116` status `ready` deltaP `-13.3988` edge `-0.0133` maxDD `-0.9491`
- `market_context_high->commodity_24h` score `-1.8529` n `105` status `ready` deltaP `-2.7529` edge `-0.1131` maxDD `-2.8212`
- `market_context_high->index_1h` score `-1.9733` n `118` status `ready` deltaP `-11.7147` edge `-0.0115` maxDD `-0.9877`
- `market_context_high->index_24h` score `-2.4462` n `105` status `ready` deltaP `-16.1707` edge `-0.0537` maxDD `-1.5022`
- `market_context_high->metal_4h` score `-2.5207` n `116` status `ready` deltaP `-6.9018` edge `-0.0301` maxDD `-2.3824`
- `market_context_high->fx_24h` score `-2.5279` n `105` status `ready` deltaP `-2.0932` edge `-0.0157` maxDD `-4.8882`
- `market_context_high->equity_4h` score `-4.2164` n `116` status `ready` deltaP `-18.4188` edge `-0.1597` maxDD `-12.646`
- `market_context_high->crypto_major_4h` score `-4.372` n `116` status `ready` deltaP `-1.3299` edge `-0.2443` maxDD `-17.9215`
- `market_context_high->equity_1h` score `-5.047` n `118` status `ready` deltaP `-16.8527` edge `-0.1118` maxDD `-10.3815`
- `market_context_high->crypto_alt_1h` score `-5.9617` n `118` status `ready` deltaP `-12.3642` edge `-0.1476` maxDD `-14.6755`
- `market_context_high->crypto_major_1h` score `-7.2038` n `118` status `ready` deltaP `-14.2089` edge `-0.1827` maxDD `-16.1646`
- `market_context_high->crypto_alt_4h` score `-7.7036` n `116` status `ready` deltaP `-5.6823` edge `-0.2527` maxDD `-22.1109`
- `market_context_high->equity_24h` score `-9.4402` n `105` status `ready` deltaP `-17.1131` edge `-0.565` maxDD `-23.1622`
- `market_context_high->crypto_major_24h` score `-40.4805` n `105` status `ready` deltaP `-29.0427` edge `-1.7713` maxDD `-92.0096`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
