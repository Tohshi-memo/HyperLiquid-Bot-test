# Latest Relationship Scan

Mechanical scan for conditional relationships. This is not a trading signal; it is a candidate generator for private AI review and out-of-sample strategy work.

- Generated: `2026-12-08T02:37:25.295052+00:00`
- Price records: `672`
- Market context records: `8640`
- Flow alert records: `8640`
- Minimum samples: `30`
- Pattern count: `72`

- Symbol pattern count: `6195`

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

- `news_risk_high->crypto_major_24h` score `91.4764` n `53` status `ready` deltaP `60.6227` edge `7.4603` maxDD `-16.9802`
- `news_risk_high->crypto_alt_24h` score `76.131` n `53` status `ready` deltaP `57.9445` edge `6.0051` maxDD `-2.7717`
- `news_risk_high->equity_24h` score `22.8445` n `53` status `ready` deltaP `47.3725` edge `1.6051` maxDD `-0.7099`
- `news_risk_high->crypto_major_4h` score `16.2123` n `53` status `ready` deltaP `36.2` edge `1.1729` maxDD `-3.3902`
- `news_risk_high->crypto_alt_4h` score `12.0932` n `53` status `ready` deltaP `33.4187` edge `0.8646` maxDD `-3.0365`
- `news_risk_high->index_24h` score `5.9763` n `53` status `ready` deltaP `50.5117` edge `0.1755` maxDD `-0.1373`
- `news_risk_high->commodity_24h` score `4.7746` n `53` status `ready` deltaP `30.1429` edge `0.2473` maxDD `-0.6961`
- `news_risk_high->commodity_4h` score `3.7536` n `53` status `ready` deltaP `41.9179` edge `0.0576` maxDD `-0.2737`
- `news_risk_high->metal_24h` score `3.0936` n `53` status `ready` deltaP `35.7215` edge `0.0239` maxDD `-0.0059`
- `news_risk_high->crypto_major_1h` score `3.0869` n `53` status `ready` deltaP `12.5918` edge `0.3017` maxDD `-8.2723`
- `news_risk_high->fx_4h` score `3.0734` n `53` status `ready` deltaP `37.802` edge `0.0224` maxDD `-0.1304`
- `news_risk_high->crypto_alt_1h` score `1.656` n `53` status `ready` deltaP `6.423` edge `0.1915` maxDD `-6.039`
- `news_risk_high->commodity_1h` score `1.1495` n `53` status `ready` deltaP `16.2157` edge `0.0146` maxDD `-0.1532`
- `news_risk_high->metal_4h` score `1.1366` n `53` status `ready` deltaP `18.8219` edge `0.0042` maxDD `-0.1305`
- `news_risk_high->equity_4h` score `0.8663` n `53` status `ready` deltaP `4.3546` edge `0.1019` maxDD `-1.3657`
- `news_risk_high->fx_1h` score `0.1924` n `53` status `ready` deltaP `5.6745` edge `0.0051` maxDD `-0.1517`
- `news_risk_high->metal_1h` score `-0.3473` n `53` status `ready` deltaP `0.5254` edge `-0.0012` maxDD `-0.1665`
- `news_risk_high->equity_1h` score `-0.4391` n `53` status `ready` deltaP `-0.2542` edge `0.0228` maxDD `-2.6156`
- `news_risk_high->index_1h` score `-0.6306` n `53` status `ready` deltaP `-4.8667` edge `-0.0021` maxDD `-0.7041`
- `news_risk_high->fx_24h` score `-1.0193` n `53` status `ready` deltaP `-1.6056` edge `0.0192` maxDD `-1.4675`

## Guardrails

- No future leakage: conditions use only data available at or before the price timestamp.
- Treat thin samples as watchlist items only.
- Private strategy code must rerun validation before entry, SL/TP, or sizing decisions.
