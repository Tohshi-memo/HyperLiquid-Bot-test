# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T08:37:29.867999+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6105`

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

- `news_risk_high->crypto_major_24h` score `92.0536` n `53` status `ready` deltaP `60.6227` edge `7.5084` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `75.0465` n `53` status `ready` deltaP `53.9583` edge `5.9413` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `21.6119` n `53` status `ready` deltaP `46.6793` edge `1.507` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.0565` n `53` status `ready` deltaP `35.4378` edge `1.165` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `11.6245` n `53` status `ready` deltaP `31.8943` edge `0.8357` maxDD `-3.0365`
- `news_risk_high->commodity_24h` score `6.1622` n `53` status `ready` deltaP `34.3023` edge `0.3352` maxDD `-0.6961`
- `news_risk_high->index_24h` score `6.0914` n `53` status `ready` deltaP `51.7249` edge `0.177` maxDD `-0.1373`
- `news_risk_high->commodity_4h` score `3.6586` n `53` status `ready` deltaP `40.8508` edge `0.0568` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.1358` n `53` status `ready` deltaP `36.0681` edge `0.0251` maxDD `-0.0059`
- `news_risk_high->fx_4h` score `3.077` n `53` status `ready` deltaP `37.802` edge `0.0227` maxDD `-0.1304`
- `news_risk_high->crypto_major_1h` score `2.985` n `53` status `ready` deltaP `11.993` edge `0.2972` maxDD `-8.2723`
- `news_risk_high->crypto_alt_1h` score `1.427` n `53` status `ready` deltaP `4.926` edge `0.1824` maxDD `-6.039`
- `news_risk_high->metal_4h` score `1.3327` n `53` status `ready` deltaP `20.1939` edge `0.0114` maxDD `-0.1305`
- `news_risk_high->commodity_1h` score `1.1662` n `53` status `ready` deltaP `16.5151` edge `0.014` maxDD `-0.1532`
- `news_risk_high->equity_4h` score `0.3914` n `53` status `ready` deltaP `2.6778` edge `0.0735` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1553` n `53` status `ready` deltaP `5.2254` edge `0.005` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.1952` n `53` status `ready` deltaP `2.0224` edge `0.0015` maxDD `-0.1665`
- `news_risk_high->index_1h` score `-0.703` n `53` status `ready` deltaP `-6.0643` edge `-0.0034` maxDD `-0.7041`
- `news_risk_high->equity_1h` score `-0.71` n `53` status `ready` deltaP `-1.9009` edge `0.0112` maxDD `-2.6156`
- `news_risk_high->fx_24h` score `-1.0705` n `53` status `ready` deltaP `-2.1256` edge `0.0161` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
