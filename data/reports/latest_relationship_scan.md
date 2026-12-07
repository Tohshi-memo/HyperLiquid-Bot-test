# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-07T08:52:41.633401+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6121`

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

- `news_risk_high->crypto_major_24h` score `88.1526` n `53` status `ready` deltaP `53.98` edge `7.2276` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `74.2282` n `53` status `ready` deltaP `56.8396` edge `5.8539` maxDD `-2.7717`
- `market_context_high->crypto_major_4h` score `25.9749` n `33` status `ready` deltaP `51.8477` edge `1.824` maxDD `-0.0727`
- `market_context_high->crypto_alt_4h` score `21.9714` n `33` status `ready` deltaP `49.2378` edge `1.5027` maxDD `0.0`
- `news_risk_high->equity_24h` score `15.9613` n `53` status `ready` deltaP `37.7424` edge `1.0957` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `14.334` n `53` status `ready` deltaP `32.2365` edge `1.0428` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `10.8221` n `53` status `ready` deltaP `30.3699` edge `0.779` maxDD `-3.0365`
- `market_context_high->crypto_major_1h` score `5.7757` n `33` status `ready` deltaP `17.3789` edge `0.4335` maxDD `-2.7775`
- `market_context_high->crypto_alt_1h` score `5.4028` n `33` status `ready` deltaP `18.3134` edge `0.3755` maxDD `-1.7884`
- `news_risk_high->index_24h` score `4.5861` n `53` status `ready` deltaP `40.5431` edge `0.1261` maxDD `-0.1373`
- `market_context_high->equity_4h` score `3.7277` n `33` status `ready` deltaP `19.9834` edge `0.2298` maxDD `-1.8569`
- `news_risk_high->fx_4h` score `3.2691` n `53` status `ready` deltaP `39.7837` edge `0.0255` maxDD `-0.1304`
- `news_risk_high->commodity_4h` score `3.1323` n `53` status `ready` deltaP `37.4972` edge `0.0353` maxDD `-0.2737`
- `news_risk_high->crypto_major_1h` score `2.4693` n `53` status `ready` deltaP `10.3463` edge `0.2652` maxDD `-8.2723`
- `news_risk_high->commodity_24h` score `2.0527` n `53` status `ready` deltaP `21.0495` edge `0.0811` maxDD `-0.6961`
- `news_risk_high->metal_24h` score `2.0357` n `53` status `ready` deltaP `28.8424` edge `-0.0184` maxDD `-0.0059`
- `news_risk_high->metal_4h` score `1.2691` n `53` status `ready` deltaP `20.1939` edge `0.0061` maxDD `-0.1305`
- `market_context_high->fx_4h` score `1.2332` n `33` status `ready` deltaP `18.5144` edge `0.0105` maxDD `-0.1598`
- `news_risk_high->crypto_alt_1h` score `1.2123` n `53` status `ready` deltaP `4.4769` edge `0.1675` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `0.8356` n `53` status `ready` deltaP `12.9223` edge `0.0104` maxDD `-0.1532`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
